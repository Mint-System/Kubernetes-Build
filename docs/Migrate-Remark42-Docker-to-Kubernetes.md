# Remark42 Migration

This guide describes how to migrate Remark42 data from a Docker container (deployed with Ansible) to the new Helm chart deployment on Kubernetes.

## Prerequisites

- Access to the Docker host running the existing Remark42 container
- `kubectl` configured to access the target Kubernetes cluster and namespace
- The Helm chart deployed with a `ReadWriteOnce` PVC (`data-remark42`)

## Overview

Remark42 stores all state — comments, users and uploaded images — on disk under `/srv/var`. The simplest and most reliable migration is to copy the entire data directory from the old container into the new PVC.

### 1. Stop the old container

Stop the Docker container so that no new comments are written during the migration:

```bash
docker stop remark01
```

### 2. Export the data from the Docker volume

Create a tar archive of the Remark42 data volume. Replace `remark_data01` with the volume name configured in your Ansible role (`remark42_volume_name`).

```bash
docker run --rm -v remark_data01:/srv/var -v "$PWD":/backup alpine \
  tar czf /backup/remark42-data.tar.gz -C /srv/var .
```

This writes `remark42-data.tar.gz` to the current directory (≈7 MB for a small site).

Download the `remark42-data.tar.gz` to the localhost.

### 3. Restore into the PVC

Remark42 holds the bbolt databases open, so its pod must not run while the data is written. The PVC is `ReadWriteOnce`, so a second pod can only mount it after the deployment is scaled down:

```bash
kubectl scale deployment remark42-remark42 --replicas=0
kubectl wait --for=delete pod -l app=remark42 --timeout=60s
```

Stream the archive from stdin into a throwaway pod that mounts the PVC and deletes itself after the copy:

```bash
kubectl run remark42-restore --rm -i --restart=Never --image=alpine \
  --overrides='{"spec":{"containers":[{"name":"remark42-restore","image":"alpine","stdin":true,"stdinOnce":true,"command":["tar","xzf","-","-C","/srv/var"],"volumeMounts":[{"name":"data","mountPath":"/srv/var"}]}],"volumes":[{"name":"data","persistentVolumeClaim":{"claimName":"data-remark42"}}]}}' \
  < remark42-data.tar.gz
```

The archive stores ownership as `1001:1001`, which matches the Remark42 user, so no `chown` is needed. Verify after scaling up:

```bash
kubectl scale deployment remark42-remark42 --replicas=1
kubectl exec deploy/remark42-remark42 -- ls -ln /srv/var
```

### 4. Verify

Check that the pod starts and Remark42 serves the migrated comments:

```bash
kubectl logs -f deployment/remark42-remark42
curl -s "https://comment.cluster.example.com/api/v1/find?site=<site>&url=<post-url>" | jq -r '.comments[] | "\(.user.name): \(.text)"'
```

## Post-migration

- Update the DNS CNAME for `comment.example.com` to the cluster domain (`comment.cluster.example.com`) and apply it with `tofu apply -target=<record>`.
- Wait for the record TTL to expire before validating the custom domain; until then resolvers keep returning the old address.
- Uncomment `ingress.customDomain` in the project `values.yaml` and run `task upgrade-release`; cert-manager reissues the certificate with the additional SAN.
- Remove the old Docker container and volume once the migration is verified.
- Enable K8up backups (`k8up.enabled: true`) and create the `s3-credentials` secret.

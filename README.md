# Kubernetes Build

[![build-package](https://github.com/Mint-System/Kubernetes-Build/actions/workflows/build-package.yml/badge.svg)](https://github.com/Mint-System/Kubernetes-Build/actions/workflows/build-package.yml) [![test-project](https://github.com/Mint-System/Kubernetes-Build/actions/workflows/test-project.yml/badge.svg)](https://github.com/Mint-System/Kubernetes-Build/actions/workflows/test-project.yml) [![deploy-docs](https://github.com/Mint-System/Kubernetes-Build/actions/workflows/deploy-docs.yml/badge.svg)](https://github.com/Mint-System/Kubernetes-Build/actions/workflows/deploy-docs.yml) [![matrix-badge](https://matrix.to/img/matrix-badge.svg)](https://matrix.to/#/#kubernetes-build:mint-system.ch)

The Mint System collection of Helm charts.

---

Read the docs at [kubernetes.build](https://kubernetes.build).

## Setup

Clone this repo and enter the folder:

```bash
git clone git@github.com:Mint-System/Kubernetes-Build.git
cd Kubernetes-Build
```

Setup bash/zsh alias `task='./task'` with optional [completion](https://taskfile.build/#completion)

Show all available commands:

```bash
task help
```

## Documentation

Initialize the documentation build dependencies:

```bash
task init-zensical-docs
```

Run the documentation development server:

```bash
task dev-zensical-docs
```

Build the documentation website:

```bash
task build-zensical-docs
```

Serve the built documentation:

```bash
task serve-zensical-docs
```

## License

[AGPL-3.0-only](LICENSE)

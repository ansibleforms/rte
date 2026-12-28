# AnsibleForms RTE Images

[![CI](https://img.shields.io/github/actions/workflow/status/ansibleforms/rte/ci.yml?branch=main&label=CI)](https://github.com/ansibleforms/rte/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-ansibleforms.com-informational)](https://ansibleforms.com)

The runtime environment (RTE) images that run the playbooks of [AnsibleForms](https://github.com/ansibleforms/ansibleforms), built in three layers.
Each one is published on `ghcr.io/ansibleforms` with every AnsibleForms release, under the same tags as the app.

| Image | What it holds |
|---|---|
| `ansibleforms-rte-base` | Node.js (without npm), the RTE server, git and ssh |
| `ansibleforms-rte-core` | base + python and ansible-core: to build on |
| `ansibleforms-rte-full` | core + common collections: ready to run |

Pull the one ready to run:

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

## Features

- **Three layers:** each image builds on the one before, so your own RTE starts from the layer it needs
- **Follows the app:** built from the AnsibleForms server of each release, tagged x.y.z, x.y, x and latest
- **Two architectures:** linux/amd64 and linux/arm64 under every tag
- **Refreshed every day:** the latest release is rebuilt for Debian's security fixes and newer collections
- **Release candidates:** an app pull request's test images get RTE images of the same candidate
- **Pinned:** base images by digest and python packages by version, moved by Dependabot
- **Never root:** the RTE and its playbooks run as `node` (uid 1000)

## How it works

The images are layers that build on each other, and a job runs in the image its runner is set to use:

- **With the Go runner:** each job runs in a container of the image `RTE_IMAGE` names
- **With the Node RTE:** the image is the runner itself, and its playbooks run inside it
- **Built from the controller:** rte-base takes the server code of a controller release
- **Published with the controller:** each controller release publishes them under its tags
- **Your own image:** build on rte-core or rte-full, or define one in the Designer and build it there

## The AnsibleForms ecosystem

The repositories that make up AnsibleForms:

| Repository | Description |
| ---------- | ----------- |
| [controller](https://github.com/ansibleforms/ansibleforms) | The Controller: self-service forms, Designer, REST API and jobs |
| [installer](https://github.com/ansibleforms/installer) | Installs or upgrades a Controller, Runner or Builder in one command |
| [docker](https://github.com/ansibleforms/docker) | Docker Compose setup for the Controller, with MySQL and samples |
| [helm-charts](https://github.com/ansibleforms/helm-charts) | Helm chart for the Controller and its database on Kubernetes |
| [runner](https://github.com/ansibleforms/runner) | The Runner: runs the Controller's playbooks and workflows in containers |
| [builder](https://github.com/ansibleforms/builder) | The Builder: builds the Ansible execution environments |
| [rte](https://github.com/ansibleforms/rte) | Ready-made Ansible execution environments (RTE): base, core and full |
| [website](https://github.com/ansibleforms/website) | Source of the documentation at ansibleforms.com |

## Contributing

Contributions are welcome. Start with these files:

- [CONTRIBUTING.md](CONTRIBUTING.md): how to build and test the images, and how they are published
- [CHANGELOG.md](CHANGELOG.md): the changes in every release
- [SECURITY.md](SECURITY.md): how to report a security issue

## License

[GPL-3.0](LICENSE).

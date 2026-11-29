# AnsibleForms RTE Images

[![CI](https://img.shields.io/github/actions/workflow/status/ansibleforms/rte/ci.yml?branch=main&label=CI)](https://github.com/ansibleforms/rte/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-ansibleforms.com-informational)](https://ansibleforms.com)

The runtime environment (RTE) images that run the playbooks of [AnsibleForms](https://github.com/ansibleforms/ansibleforms), built in three layers.
Each one is published on `ghcr.io/ansibleforms` with every AnsibleForms release, under the same tags as the app.

| Image | What it holds |
|---|---|
| `ansibleforms-rte-base` | Node.js, the RTE server, git and ssh |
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
- **Refreshed every week:** the latest release is rebuilt for Debian's security fixes and newer collections
- **Release candidates:** an app pull request's test images get RTE images of the same candidate
- **Pinned:** base images by digest and python packages by version, moved by Dependabot
- **Never root:** the RTE and its playbooks run as `node` (uid 1000)
- **Examples:** Dockerfiles for an RTE of your own, with your collections and libraries

## How it works

The images are layers that build on each other, and a job runs in the image its runner is set to use:

- **With the Go runner:** each job runs in a container of the image `RTE_IMAGE` names
- **With the Node RTE:** the image is the runner itself, and its playbooks run inside it
- **Built from the controller:** rte-base takes the controller's server code of a release, from its checkout
- **Published with the app:** an app release builds and publishes its images under the same tags
- **Your own image:** build on rte-core or rte-full, or define one in the Designer and build it there

## Documentation

| Where | What |
|---|---|
| [examples/](examples/README.md) | Building an RTE of your own on these images |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How the images are built, tested and published |
| [RTE images on ansibleforms.com](https://ansibleforms.com/en/rte/images.html) | The images, their tags and the RTE contract |

## Contributing

Contributions are welcome. Start with these files:

- [CONTRIBUTING.md](CONTRIBUTING.md): how to build and test the images, and how they are published
- [CHANGELOG.md](CHANGELOG.md): the changes in every release
- [SECURITY.md](SECURITY.md): how to report a security issue

## License

[GPL-3.0](LICENSE).

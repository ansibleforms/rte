# Contributing to the AnsibleForms RTE images

Thanks for helping out. This repository builds the RTE images that run an AnsibleForms controller's playbooks.
The application itself, and the server each image runs as an RTE, live in [ansibleforms/ansibleforms](https://github.com/ansibleforms/ansibleforms).

## Table of contents

- [What lives where](#what-lives-where)
- [Building and testing](#building-and-testing)
- [Pull requests](#pull-requests)
- [Publishing](#publishing)

---

## What lives where

Each image has a folder of its own, and each one builds FROM the one before it.

| Path | Holds |
|---|---|
| `base/` | `ansibleforms-rte-base`: node and the AnsibleForms server as an RTE, built from the app's `server/` |
| `core/` | `ansibleforms-rte-core`: python, ansible-core and `requirements.txt` on the base, with the app's `ansible.cfg` |
| `full/` | `ansibleforms-rte-full`: the ansible package, `collections.yml` and `requirements.txt` on the core |
| `full/ytt/` | The Go module rte-full builds ytt from |
| `.github/registry/` | The registry CI builds the three layers through |
| `.github/workflows/` | CI, the publish, the release that follows the app, its release candidates and the weekly refresh |

---

## Building and testing

The images take files from the app as well as from here: the app is a second build context, named `app`.
Check the app out beside this repository and build the three layers, each FROM the one before:

```bash
git clone https://github.com/ansibleforms/ansibleforms ../ansibleforms
docker buildx build --build-context app=../ansibleforms -f base/Dockerfile -t rte-base:dev --load .
docker buildx build --build-context app=../ansibleforms -f core/Dockerfile --build-arg BASE_IMAGE=rte-base:dev -t rte-core:dev --load .
docker buildx build --build-context app=../ansibleforms -f full/Dockerfile --build-arg BASE_IMAGE=rte-core:dev -t rte-full:dev --load .
docker run --rm --entrypoint ansible rte-full:dev --version
```

CI does the same on amd64 and arm64 against the app's `main`, runs a playbook on rte-core and rte-full, and checks rte-full's
collections and libraries. It also checks that the python and ansible-core the Designer's RTE builder writes
(the app's `server/src/lib/eeDockerfile.js`) are the ones rte-core installs.

---

## Pull requests

Pull requests are squash-merged, and the PR title becomes the commit, so it is a Conventional Commit with a lower-case subject.
Branches are named `<type>/<description>`, and one pull request holds one change. A change to what an image holds
(python, a package, a collection) goes under Unreleased in CHANGELOG.md.

---

## Publishing

The images are published to `ghcr.io/ansibleforms` by these workflows, never by hand:

| Workflow | When | What it publishes |
|---|---|---|
| Follow app release | the app's release dispatches `app-release`, or by hand with a version | the release's images (x.y.z, x.y, x, latest), then this repository's release of that version |
| Release candidate | the app's Release candidate dispatches `app-rc` with its version and commit | `x.y.z-rc.n.m` and `latest-rc` |
| Refresh images | every Monday, or by hand | the highest release again, under its own tags, for Debian's security fixes and newer collections |
| Publish | called by the three above, or by hand | the three images of one app commit, by digest per architecture, then their tags |

A moving tag (x.y, x, latest) goes only to the highest final release of the app at the moment it is written.

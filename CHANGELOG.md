# Changelog

Each release of the RTE images has the version of the AnsibleForms release it is built from, and is published with it.
The changes made to the images between two releases wait under Unreleased and go out with the next one.

## Unreleased

### Fixed

- Playbook output no longer starts with a `CryptographyDeprecationWarning` about DSA.

## 7.14.0

The RTE images of [AnsibleForms 7.14.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.14.0).

## 7.13.0

The RTE images of [AnsibleForms 7.13.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.13.0).

### Changed

- Python 3.15.3 instead of 3.14.8: python packages added in an image of your own must support 3.15.
- ytt 0.56.0, boto3 and botocore 1.45.8 in `ansibleforms-rte-full`.

### Removed

- npm: no RTE used it, and scanners reported its modules. An image of your own that needs npm installs it.

### Security

- Node.js 26.15.1, and python, ytt and sudo with their latest security fixes.

## 7.12.0

The RTE images of [AnsibleForms 7.12.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.12.0).

## 7.11.0

The RTE images of [AnsibleForms 7.11.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.11.0).

## 7.10.0

The RTE images of [AnsibleForms 7.10.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.10.0).

## 7.9.0

The RTE images of [AnsibleForms 7.9.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.9.0).

### Removed

- The `examples/` folder: building an RTE of your own is described on ansibleforms.com, and the Designer builds one.

## 7.8.0

The RTE images of [AnsibleForms 7.8.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.8.0).

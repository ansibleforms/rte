<!--
The TITLE must be a Conventional Commit - `fix: ...`, `feat: ...` - because it becomes the
squash commit. See CONTRIBUTING.md.
-->

## What this changes

<!-- One or two sentences. If it follows an AnsibleForms change, link that pull request. -->

## Checklist

- [ ] Branch is named `<type>/<description>` and the title is a Conventional Commit
- [ ] The images build locally against the app (`--build-context app=...`), or CI built them
- [ ] Ran a playbook on the changed image, or the change does not affect what it runs
- [ ] A python, collection or package change is under Unreleased in CHANGELOG.md

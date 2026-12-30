# The AnsibleForms RTE, layer 2 of 3 - the one to build on : the base
# (rte-base) + python 3.15, ansible-core and the few libraries most playbooks expect
# (requirements.txt, beside this file). No collections : add the ones your playbooks use.
#
#   FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
#   RUN ansible-galaxy collection install vmware.vmware -p /usr/share/ansible/collections
#   RUN pip install --no-cache-dir pyvmomi
#
# More on ansibleforms.com (rte/images.html). Ready to run, with the collections and libraries most playbooks use :
# ansibleforms-rte-full (rte-full).
#
# BASE_IMAGE : CI passes the base it built in the same run, by digest (ci.yml, publish.yml).
ARG BASE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-base:7

# uv brings the python : debian trixie packages 3.13 only, and ansible-core 2.22 runs on 3.15.
# A standalone CPython build (python-build-standalone), pinned like the rest.
FROM ghcr.io/astral-sh/uv:0.14.0@sha256:63f073253f2826c7776cfd6072c08003422c4ada0ed87c7edc734ad2358f2c7f AS uv
# only says which python uv installs : nothing of this image goes into ours. As an image it is a
# version Dependabot proposes, which it does not for an ARG. The app's release.yml reads the tag too
FROM python:3.15.3-slim-trixie@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a AS python

FROM ${BASE_IMAGE}

# the base runs as node : root for the installs, node again at the end
USER root

ARG VERSION=
LABEL org.opencontainers.image.title="AnsibleForms RTE (core)" \
      org.opencontainers.image.description="Runtime environment that runs Ansible playbooks for AnsibleForms : python, ansible-core and the essentials" \
      org.opencontainers.image.version="${VERSION}"

ENV UV_PYTHON_INSTALL_DIR=/opt/python
RUN --mount=from=uv,source=/uv,target=/usr/local/bin/uv \
    --mount=from=python,source=/usr/local/include,target=/tmp/python \
    version="$(sed -n 's/^#define PY_VERSION *"\(.*\)".*/\1/p' /tmp/python/python3.*/patchlevel.h)" \
 && test -n "$version" \
 && uv python install "$version" \
 && uv venv --seed --python "$version" /venv \
 && chmod -R a+rX /opt/python /venv
ENV PATH="/venv/bin:$PATH"
# ansible-core imports the DSA keys cryptography 51 deprecates, and every command warned of it.
# Only that message is hidden. To remove once ansible-core no longer warns (ansible/ansible#88014)
ENV PYTHONWARNINGS="ignore:DSA is deprecated"

COPY core/requirements.txt /tmp/rte-requirements.txt
RUN pip install --no-cache-dir -r /tmp/rte-requirements.txt && rm /tmp/rte-requirements.txt
# the app's ansible.cfg (the second build context, app)
COPY --from=app server/ansible.cfg /etc/ansible/ansible.cfg

# the venv belongs to node : the "Pip Install Package" maintenance form, and a layer built on
# this one, install into it without root
RUN chown -R node:node /venv /home/node
USER node

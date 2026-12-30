# The AnsibleForms RTE, layer 3 of 3 - the one to run : the RTE (rte-core) + the
# ansible package with its collections, at the version that matches rte-core's ansible-core,
# the python libraries (full/requirements.txt), the NetApp, AWS and community
# collections (full/collections.yml) and the os tools the AnsibleForms 6.5 image had.
# The default of the Helm chart and the docker setup : playbooks from 6.5 find what they used.
#
# Want a smaller image ? Take ansibleforms-rte-core and add only what your playbooks use.
#
# BASE_IMAGE : CI passes the RTE it built in the same run, by digest (ci.yml, publish.yml).
ARG BASE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-core:7
ARG PREVIOUS_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7

# ytt built from its module (ytt/go.mod) : Dependabot moves its version there and the go it is
# built with here, which it does not for a downloaded binary. The version is set as ytt's own
# release does : a template may ask for a minimum one
FROM golang:1.27.5-trixie@sha256:9e90ede802d84ae4c908cea5ebd9751386bd5c925d94e51c45b38844341e4e50 AS ytt
WORKDIR /src
COPY full/ytt/go.mod full/ytt/go.sum ./
RUN version="$(go list -m -f '{{.Version}}' carvel.dev/ytt)" \
 && CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X carvel.dev/ytt/pkg/version.Version=${version#v}" \
      -o /ytt carvel.dev/ytt/cmd/ytt \
 && /ytt version

# the last image published : its collections stand in for Ansible Galaxy's when that is down
FROM ${PREVIOUS_IMAGE} AS previous

FROM ${BASE_IMAGE}

# the core runs as node : root for the installs, node again at the end
USER root

ARG VERSION=
LABEL org.opencontainers.image.title="AnsibleForms RTE (full)" \
      org.opencontainers.image.description="The AnsibleForms RTE ready to run : ansible with its collections, and the python libraries and tools the 6.5 image had" \
      org.opencontainers.image.version="${VERSION}"

# ytt and the mariadb client were in the 6.5 image too : playbooks may call them
RUN apt-get update \
 && apt-get install -y --no-install-recommends libxslt1.1 curl wget vim sudo tzdata mariadb-client \
 && rm -rf /var/lib/apt/lists/*
COPY --from=ytt /ytt /usr/local/bin/ytt

COPY full/requirements.txt /tmp/full-requirements.txt
COPY full/collections.yml /tmp/full-collections.yml
RUN pip install --no-cache-dir -r /tmp/full-requirements.txt
# Galaxy down : the collections of the last image published. Every one of the file has to be there
# in the end, so one added while Galaxy is down fails the build instead of being left out
RUN --mount=from=previous,source=/usr/share/ansible/collections,target=/tmp/previous \
    { ansible-galaxy collection install -r /tmp/full-collections.yml -p /usr/share/ansible/collections \
      || { echo "WARNING: Ansible Galaxy failed, the collections of the last image published are used" \
           && mkdir -p /usr/share/ansible/collections \
           && cp -a /tmp/previous/. /usr/share/ansible/collections/ ; } ; } \
 && ansible-galaxy collection list > /tmp/installed \
 && for name in $(sed -n 's/^ *- name: *//p' /tmp/full-collections.yml); do \
      grep -q "^$name " /tmp/installed || { echo "ERROR: no collection $name" ; exit 1 ; } ; \
    done \
 && rm /tmp/full-requirements.txt /tmp/full-collections.yml /tmp/installed

# what was installed belongs to node, and its home (ansible-galaxy, run as root here, wrote
# ~/.ansible) : the maintenance forms (pip, ansible-galaxy) and a layer
# built on this one install without root
RUN chown -R node:node /venv /usr/share/ansible/collections /home/node
USER node

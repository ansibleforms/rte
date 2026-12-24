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
FROM ${BASE_IMAGE}

# the core runs as node : root for the installs, node again at the end
USER root

ARG VERSION=
LABEL org.opencontainers.image.title="AnsibleForms RTE (full)" \
      org.opencontainers.image.description="The AnsibleForms RTE ready to run : ansible with its collections, and the python libraries and tools the 6.5 image had" \
      org.opencontainers.image.version="${VERSION}"

# ytt and the mariadb client were in the 6.5 image too : playbooks may call them
ARG YTT_VERSION=0.56.0
ARG YTT_SHA256_AMD64=b6dd3ed8774c98e17f0e6d5d50486ab796b455d4068cc2dde761e78694303300
ARG YTT_SHA256_ARM64=291f93782a09e18157ba43e17476c2644477fae0e81277452a25ff545f47fbb1
# set by the builder from the target platform (docker buildx, podman) : no default here, a
# default would be kept over that value and an arm64 image would get the amd64 binary
ARG TARGETARCH
RUN apt-get update \
 && apt-get install -y --no-install-recommends libxslt1.1 curl wget vim sudo tzdata mariadb-client \
 && rm -rf /var/lib/apt/lists/* \
 && case "$TARGETARCH" in \
      amd64) sum="$YTT_SHA256_AMD64" ;; \
      arm64) sum="$YTT_SHA256_ARM64" ;; \
      *) echo "no ytt for $TARGETARCH" >&2; exit 1 ;; \
    esac \
 && curl -fsSL -o /usr/local/bin/ytt "https://github.com/carvel-dev/ytt/releases/download/v${YTT_VERSION}/ytt-linux-${TARGETARCH}" \
 && echo "$sum  /usr/local/bin/ytt" | sha256sum -c - \
 && chmod +x /usr/local/bin/ytt

COPY full/requirements.txt /tmp/full-requirements.txt
COPY full/collections.yml /tmp/full-collections.yml
RUN pip install --no-cache-dir -r /tmp/full-requirements.txt \
 && ansible-galaxy collection install -r /tmp/full-collections.yml -p /usr/share/ansible/collections \
 && rm /tmp/full-requirements.txt /tmp/full-collections.yml

# what was installed belongs to node, and its home (ansible-galaxy, run as root here, wrote
# ~/.ansible) : the maintenance forms (pip, ansible-galaxy) and a layer
# built on this one install without root
RUN chown -R node:node /venv /usr/share/ansible/collections /home/node
USER node

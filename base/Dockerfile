# The AnsibleForms RTE, layer 1 of 3 : node and the AnsibleForms server (AF_ROLE=rte), with
# what the server itself calls - git and ssh - and nothing else. No python and no ansible, so
# it runs no playbook by itself : it is the base for an RTE with the python and the ansible you
# choose.
#
# Built with the app as a second build context, named app (CONTRIBUTING.md) : its server/ comes
# from there.
#
#   ansibleforms-rte-base     this image
#     └ ansibleforms-rte-core      + python, ansible-core and the essentials (rte-core)
#         └ ansibleforms-rte-full   + the ansible package, collections and libraries (rte-full)
#
# the jq the server's code runs (lib/jq.js) : node-jq brings one of its own, whose version only
# moves with node-jq's. From jq's own image, pinned here, so Dependabot proposes its new versions
FROM ghcr.io/jqlang/jq:1.8.2@sha256:b9c68867e5766576263a222e91db3de422d802069c7af70440e667a95344e486 AS jq

# Debian trixie, the current stable ; the python of the RTE layers comes from rte-core
# (3.15, through uv). Pinned by digest, under tags with the full version : Dependabot takes a
# closed pull request as the answer for its tag, and would stop proposing pins for a moving one.
FROM node:26.15.1-trixie-slim@sha256:a74d637856659a6f5bb7e8e815a0c9c0be1901711ae0d0279c1e8a53e8d0c27e AS builder

ARG GIT_SHA=unknown
ARG BUILD_TIME=unknown
ARG VERSION=

WORKDIR /app/server
COPY --from=app server/package*.json ./
RUN npm ci --omit=dev
COPY --from=app server .
# over node-jq's own, before the final image copies the folder : the old one stays in no layer
COPY --from=jq /jq ./node_modules/node-jq/bin/jq
# the build the server reports (/api/v2/version, the health page) ; an empty version : package.json's
RUN printf '{"version": "%s", "gitSha": "%s", "dirty": false, "buildTime": "%s"}\n' "$VERSION" "$GIT_SHA" "$BUILD_TIME" > build-info.json
# no web interface in an RTE
RUN rm -f .env.* && rm -rf ./views

# plain Debian with the node binary alone, not the node image : that one brings npm, which an RTE
# never runs and whose own modules every scanner reports. Removed in a layer of ours, its files
# would still be in the layer below, on the host's disk
FROM debian:13.8-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979 AS final

ARG VERSION=
LABEL org.opencontainers.image.source="https://github.com/ansibleforms/rte" \
      org.opencontainers.image.url="https://ansibleforms.com" \
      org.opencontainers.image.title="AnsibleForms RTE base" \
      org.opencontainers.image.description="The AnsibleForms RTE without python or ansible : the base to build your own runtime environment on" \
      org.opencontainers.image.licenses="GPL-3.0" \
      org.opencontainers.image.version="${VERSION}"

# the user the node image has, with the same uid and gid : volumes keep their owner
RUN groupadd --gid 1000 node && useradd --uid 1000 --gid node --shell /bin/bash --create-home node
COPY --from=builder /usr/local/bin/node /usr/local/bin/node

# libatomic1 and libstdc++6 for node itself ; tini as PID 1 : it hands SIGTERM to node and reaps the ansible workers a playbook leaves
# behind ; git and ssh for playbooks that clone or reach hosts, sshpass for password logins.
# upgrade : the pinned base is as old as its pin, and the weekly refresh (refresh.yml)
# rebuilds a release to pick up Debian's security fixes
RUN apt-get update \
 && apt-get upgrade -y \
 && apt-get install -y --no-install-recommends libatomic1 libstdc++6 tini git openssh-client sshpass ca-certificates \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /app/dist
# owned by `node` (uid 1000), the user the RTE and its playbooks run as
COPY --chown=node:node --from=builder /app/server/. ./
RUN mkdir -p /app/dist/persistent /home/node/.ssh /etc/ansible/collections /etc/ansible/roles /usr/share/ansible/collections \
 && chown node:node /app/dist /app/dist/persistent /home/node/.ssh /usr/share/ansible/collections \
 && chmod 700 /home/node/.ssh

ENV AF_ROLE=rte
# never root : a playbook is code a form author wrote, and it runs as this user. A layer built
# on this one switches to root for its installs and back to node at the end (rte-core)
USER node
ENV HOME=/home/node
# the port takes a connection (the app's server/healthcheck.js) ; its API answers only with the token
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 CMD ["node", "./healthcheck.js"]
ENTRYPOINT ["/usr/bin/tini", "--", "node", "./index.js"]

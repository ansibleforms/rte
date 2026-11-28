# The AnsibleForms RTE, layer 1 of 3 : node and the AnsibleForms server (AF_ROLE=rte), with
# what the server itself calls - git and ssh - and nothing else. No python and no ansible, so
# it runs no playbook by itself : it is the base for an RTE with the python and the ansible you
# choose (examples/Dockerfile.own-ansible).
#
# Built with the app as a second build context, named app (CONTRIBUTING.md) : its server/ comes
# from there.
#
#   ansibleforms-rte-base     this image
#     └ ansibleforms-rte-core      + python, ansible-core and the essentials (rte-core)
#         └ ansibleforms-rte-full   + the ansible package, collections and libraries (rte-full)
#
# Debian trixie, the current stable ; the python of the RTE layers comes from rte-core
# (3.14, through uv). Pinned by digest ; Dependabot proposes a new pin as a pull request.
FROM node:26-trixie-slim@sha256:e6bedef217677b276c591795e169840edd9096dbf13f29df8ef8d1856b8820bc AS builder

ARG GIT_SHA=unknown
ARG BUILD_TIME=unknown
ARG VERSION=

WORKDIR /app/server
COPY --from=app server/package*.json ./
RUN npm ci --omit=dev
COPY --from=app server .
# the build the server reports (/api/v2/version, the health page) ; an empty version : package.json's
RUN printf '{"version": "%s", "gitSha": "%s", "dirty": false, "buildTime": "%s"}\n' "$VERSION" "$GIT_SHA" "$BUILD_TIME" > build-info.json
# no web interface in an RTE
RUN rm -f .env.* && rm -rf ./views

FROM node:26-trixie-slim@sha256:e6bedef217677b276c591795e169840edd9096dbf13f29df8ef8d1856b8820bc AS final

ARG VERSION=
LABEL org.opencontainers.image.source="https://github.com/ansibleforms/rte" \
      org.opencontainers.image.url="https://ansibleforms.com" \
      org.opencontainers.image.title="AnsibleForms RTE base" \
      org.opencontainers.image.description="The AnsibleForms RTE without python or ansible : the base to build your own runtime environment on" \
      org.opencontainers.image.licenses="GPL-3.0" \
      org.opencontainers.image.version="${VERSION}"

# tini as PID 1 : it hands SIGTERM to node and reaps the ansible workers a playbook leaves
# behind ; git and ssh for playbooks that clone or reach hosts, sshpass for password logins.
# upgrade : the pinned base is as old as its pin, and the weekly refresh (refresh.yml)
# rebuilds a release to pick up Debian's security fixes
RUN apt-get update \
 && apt-get upgrade -y \
 && apt-get install -y --no-install-recommends tini git openssh-client sshpass ca-certificates \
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

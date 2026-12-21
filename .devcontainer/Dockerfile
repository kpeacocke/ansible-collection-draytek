FROM docker:29-cli AS docker-cli
FROM mcr.microsoft.com/devcontainers/base:ubuntu

COPY --from=docker-cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker-cli /usr/local/libexec/docker/cli-plugins/ /usr/local/libexec/docker/cli-plugins/

FROM debian:bookworm-slim

# `apt-get upgrade` pulls the Debian security updates that are newer than the base image.
RUN apt-get update \
  && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
  && apt-get install -y --no-install-recommends \
    keepalived \
    curl \
    iproute2 \
    jq \
    ca-certificates \
  && rm -rf /var/lib/apt/lists/*

COPY docker/keepalived/entrypoint.sh /entrypoint.sh
COPY docker/keepalived/keepalived.conf.template /keepalived.conf.template
COPY docker/keepalived/notify.sh /notify.sh

RUN chmod +x /entrypoint.sh /notify.sh

ENTRYPOINT ["/entrypoint.sh"]

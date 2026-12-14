ARG UBUNTU_VERSION=24.04
FROM ubuntu:${UBUNTU_VERSION}
ARG UBUNTU_VERSION

# ssh.service is left disabled, as on a stock install, where ssh.socket
# activates it. Enabling it creates the sshd.service alias, which a stock host
# does not have, and hides any task or handler that depends on it.
#
# Ubuntu 26.04 installs sudo-rs alongside sudo and selects it as sudo and
# visudo, so the image does the same there.
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        cron \
        kmod \
        openssh-server \
        python3 \
        python3-apt \
        sudo \
        systemd \
        systemd-sysv \
        $([ "$UBUNTU_VERSION" = "24.04" ] || echo sudo-rs) \
    && rm -rf /var/lib/apt/lists/*

CMD ["/sbin/init"]

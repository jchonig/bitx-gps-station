# Build and test image. Bookworm matches the oldest Raspberry Pi OS the
# package targets, so the tests run on its Python (3.11) and the .deb is
# built with its debhelper.
FROM debian:bookworm-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        apt-utils \
        build-essential \
        debhelper \
        dpkg-dev \
        fakeroot \
        gnupg \
        lintian \
        python3 \
        python3-pytest \
        python3-venv \
        shellcheck \
    && rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /opt/ruff \
    && /opt/ruff/bin/pip install --no-cache-dir ruff==0.17.8 \
    && ln -s /opt/ruff/bin/ruff /usr/local/bin/ruff

WORKDIR /src

FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

HEALTHCHECK NONE

ENTRYPOINT []

ARG USER_NAME=default
ARG USER_HOME=/home/default
ARG USER_ID=1000
ARG USER_GECOS=Default

SHELL ["/bin/ash", "-euo", "pipefail", "-c"]

RUN apk upgrade --no-cache \
    && apk add --no-cache \
    audiofile=0.3.6-r3 \
    blind=1.1-r6 \
    coreutils=9.11-r3 \
    curl=8.24.0-r0 \
    darkice=1.6-r0 \
    ffmpeg=9.1-r0 \
    ffmpegthumbnailer=2.2.4-r1 \
    ffmpegthumbs=26.08.3-r0 \
    flac=1.5.0-r0 \
    git=2.56.1-r0 \
    mkvtoolnix=104.0-r0 \
    mlt=7.42.0-r0 \
    mp3splt=2.6.2-r1 \
    pipx=1.18.16-r0 \
    py3-pip=26.2.1-r1 \
    python3=3.14.11-r0 \
    pipewire=1.6.12-r2 \
    soundtouch=2.4.1-r0 \
    v4l-utils=1.32.0-r1 \
    wavpack=5.9.0-r0 \
    x265=4.2-r0 \
    && apk cache --no-cache clean \
    && rm -rf /var/cache/apk/*

COPY pipx /tmp/pipx

# Each pipx/*/requirements.txt is a pip-compile lock, with hashes, of the
# requirements.in next to it. Install the pip of pipx's shared venv, then each
# app in its own venv. --require-hashes fails the build if a package is missing
# from the lock. The shared venv is created first because pipx passes
# --pip-args to its creation too, and pip is only in the _shared lock. The pip
# backend is explicit because pipx would switch to uv if it were installed.
RUN pipx ensurepath --global \
    && pipx upgrade-shared --global --pip-args="--no-cache-dir --require-hashes --constraint=/tmp/pipx/_shared/requirements.txt" \
    && for app in /tmp/pipx/[!_]*/; do \
        pipx install --backend=pip --global --pip-args="--no-cache-dir --require-hashes --constraint=${app}requirements.txt" "$(sed -e 's/#.*//' -e '/^[[:space:]]*$/d' "${app}requirements.in")" || exit 1; \
    done \
    && rm -rf /tmp/pipx

RUN adduser \
  --home "${USER_HOME}" \
  --uid "${USER_ID}" \
  --gecos "${USER_GECOS}" \
  --disabled-password \
  "${USER_NAME}"

USER "${USER_NAME}"

ENV HOME="${USER_HOME}"

WORKDIR "${HOME}"

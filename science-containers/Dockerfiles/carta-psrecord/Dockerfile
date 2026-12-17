FROM ubuntu:24.04

# CARTA release to install. The build fails if the PPA does not provide this
# version, so an outdated (e.g. vulnerable 6.0.0) image is never produced.
ARG CARTA_VERSION=6.0.1

RUN apt update && \
    apt install -y software-properties-common && \
    add-apt-repository ppa:cartavis-team/carta && \
    apt update && \
    apt install -y carta python3-pip python3-matplotlib python3-psutil && \
    installed="$(dpkg-query -W -f='${Version}' carta)" && \
    echo "Installed carta package version: ${installed}" && \
    case "${installed}" in \
      "${CARTA_VERSION}"|"${CARTA_VERSION}"[-~+]*) ;; \
      *) echo "ERROR: expected CARTA ${CARTA_VERSION}, got ${installed}" >&2; exit 1 ;; \
    esac

# matplotlib/psutil come from apt: pip cannot replace the Debian numpy that CARTA pulls in.
RUN pip3 install --break-system-packages --no-deps psrecord

RUN mkdir /carta
WORKDIR /carta

EXPOSE 6901

RUN chmod -R a+rwx /carta

ENV HOME=/carta
ENV CARTA_DOCKER_DEPLOYMENT=1

# Optional: set at build (`--build-arg`) or runtime (`-e`) so psrecord uses `--duration` and exits without relying on a manual session stop.
# Example timed diagnostics build: --build-arg PSRECORD_DURATION_SECONDS=600
ARG PSRECORD_DURATION_SECONDS=
ENV PSRECORD_DURATION_SECONDS=${PSRECORD_DURATION_SECONDS}

COPY start.sh /carta/start.sh
RUN chmod +x /carta/start.sh

CMD ["/carta/start.sh"]

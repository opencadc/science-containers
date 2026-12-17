FROM ubuntu:24.04

# CARTA release to install. The build fails if the PPA does not provide this
# version, so an outdated (e.g. vulnerable 6.0.0) image is never produced.
ARG CARTA_VERSION=6.0.1

RUN apt update && \
    apt install -y software-properties-common && \
    add-apt-repository ppa:cartavis-team/carta && \
    apt update && \
    apt install -y carta && \
    installed="$(dpkg-query -W -f='${Version}' carta)" && \
    echo "Installed carta package version: ${installed}" && \
    case "${installed}" in \
      "${CARTA_VERSION}"|"${CARTA_VERSION}"[-~+]*) ;; \
      *) echo "ERROR: expected CARTA ${CARTA_VERSION}, got ${installed}" >&2; exit 1 ;; \
    esac

RUN mkdir /carta
WORKDIR /carta

EXPOSE 6901

RUN chmod -R a+rwx /carta

ENV HOME=/carta
ENV CARTA_DOCKER_DEPLOYMENT=1

COPY start.sh /carta/start.sh
RUN chmod +x /carta/start.sh

CMD ["/carta/start.sh"]

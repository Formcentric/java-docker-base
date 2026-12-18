# Liberica base image, e.g. bellsoft/liberica-runtime-container:jre-21-glibc
ARG BASE_IMAGE

FROM ${BASE_IMAGE}

RUN apk upgrade --no-cache && \
    apk add --no-cache \
        ca-certificates \
        curl \
        wget \
        coreutils \
        fontconfig \
        font-dejavu && \
    rm -rf /tmp/* /var/tmp/* && \
    addgroup -g 1000 formcentric && \
    adduser -u 1000 -G formcentric -h /formcentric -D formcentric

USER formcentric:formcentric

WORKDIR /formcentric

COPY --chown=formcentric:formcentric run.sh .
RUN chmod +x run.sh

COPY --chown=formcentric:formcentric app.jar app.jar

ENTRYPOINT ["./run.sh"]

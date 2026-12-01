ARG OPENPBS_VERSION="23.06.06"
ARG TARGETARCH

FROM rockylinux:10 AS builder

ARG OPENPBS_VERSION

RUN dnf install -y dnf-plugins-core                                                        \
 && dnf config-manager --set-enabled crb                                                   \
 && dnf groupinstall -y "Development Tools"                                                \
 && dnf install -y                                                                         \
        hwloc-devel                                                                        \
        libX11-devel                                                                       \
        libXt-devel                                                                        \
        libedit-devel                                                                      \
        libical-devel                                                                      \
        ncurses-devel                                                                      \
        perl                                                                               \
        postgresql-devel                                                                   \
        python3-devel                                                                      \
        tcl-devel                                                                          \
        tk-devel                                                                           \
        swig                                                                               \
        expat-devel                                                                        \
        openssl-devel                                                                      \
 && dnf clean all

WORKDIR /usr/src

RUN curl -fsSL -o pbs.tar.gz                                                               \
        https://github.com/openpbs/openpbs/archive/refs/tags/v${OPENPBS_VERSION}.tar.gz    \
 && tar -xzf pbs.tar.gz                                                                    \
 && rm -f pbs.tar.gz

COPY patches/001-remove-legacy-python-headers.patch                                        \
     openpbs-${OPENPBS_VERSION}/
 
WORKDIR /usr/src/openpbs-${OPENPBS_VERSION}

RUN patch -p1 < 001-remove-legacy-python-headers.patch                                     \
 && ./autogen.sh                                                                           \
 && ./configure --prefix=/opt/pbs                                                          \
 && make -j$(nproc)                                                                        \
 && make install                                                                           \
 && make clean

RUN python3 -m venv /opt/venv                                                              \
 && /opt/venv/bin/pip install --no-cache-dir supervisor

FROM rockylinux:10

ARG COMMIT="none"
ARG CREATION_DATE="none"
ARG OPENPBS_VERSION
ARG TARGETARCH

LABEL org.opencontainers.image.authors="Iacopo Colonnelli <iacopo.colonnelli@unito.it>"
LABEL org.opencontainers.image.base.name="docker.io/rockylinux:10"
LABEL org.opencontainers.image.created="${CREATION_DATE}"
LABEL org.opencontainers.image.licenses="OpenSSL"
LABEL org.opencontainers.image.revision="${COMMIT}"
LABEL org.opencontainers.image.ref.name="alphaunito/openpbs-server"
LABEL org.opencontainers.image.source="https://github.com/alpha-unito/docker-for-hpc"
LABEL org.opencontainers.image.title="OpenPBS management node"
LABEL org.opencontainers.image.version="${OPENPBS_VERSION}"

RUN dnf install -y                                                                         \
        findutils                                                                          \
        munge                                                                              \
        openssh-clients                                                                    \
        openssh-server                                                                     \
        procps                                                                             \
        hwloc-libs                                                                         \
        libical                                                                            \
        postgresql                                                                         \
        postgresql-contrib                                                                 \
        postgresql-server                                                                  \
 && dnf clean all                                                                          \
 && ssh-keygen -A                                                                          \
 && curl -fsSL -o /bin/gosu                                                                \
        https://github.com/tianon/gosu/releases/download/1.17/gosu-${TARGETARCH}           \
 && chmod +x /bin/gosu                                                                     \
 && gosu nobody true                                                                       \
 && mkdir -p                                                                               \
        /run/munge                                                                         \
        /run/postgresql                                                                    \
        /run/sshd                                                                          \
        /var/log/munge                                                                     \
 && chown munge:munge                                                                      \
        /run/munge                                                                         \
        /var/log/munge                                                                     \
 && chown postgres:postgres                                                                \
        /run/postgresql                                                                    \
 && ln -s /usr/lib64/libmunge.so.2 /usr/lib64/libmunge.so                                  \
 && adduser hpcuser

COPY --from=builder /opt/pbs /opt/pbs
COPY --from=builder /opt/venv /opt/venv

COPY config/pbs.conf                                                                       \
    /etc/pbs.conf

COPY config/supervisord.conf                                                               \
     /etc/supervisor/conf.d/

COPY scripts/healthcheck                                                                   \
     scripts/run-munge                                                                     \
     scripts/run-openpbs                                                                   \
     scripts/run-sshd                                                                      \
     /bin/

RUN /opt/pbs/libexec/pbs_postinstall                                                       \
        server ${OPENPBS_VERSION} /opt/pbs /var/spool/pbs postgres

ENV PATH="${PATH}:/opt/pbs/bin:/opt/venv/bin"

HEALTHCHECK --start-period=10s CMD healthcheck

EXPOSE 22 15001-15009 17001

WORKDIR /home/hpcuser

ENTRYPOINT ["supervisord", "-c", "/etc/supervisor/conf.d/supervisord.conf"]
FROM golang:1.24-bullseye AS tools

ENV BUF_BIN="/usr/local/bin"
ENV VERSION="1.67.0"

RUN curl -sSL \
    "https://github.com/bufbuild/buf/releases/download/v${VERSION}/buf-$(uname -s)-$(uname -m)" \
    -o "${BUF_BIN}/buf" && \
    chmod +x "${BUF_BIN}/buf"


FROM eclipse-temurin:21-jdk AS builder

ENV BUF_BIN="/usr/local/bin"

ARG MAVEN_VERSION=3.9.16
ARG MAVEN_HOME=/usr/share/maven
ARG SYNC_PROTO_REPO=https://github.com/ufukpalavar52/sync-proto.git
ARG SYNC_GATEWAY_REPO=https://github.com/ufukpalavar52/sync-gw.git

COPY --from=tools ${BUF_BIN}/buf /usr/local/bin/buf

RUN apt-get update && \
    apt-get install -y wget unzip git && \
    rm -rf /var/lib/apt/lists/*

RUN wget -q https://dlcdn.apache.org/maven/maven-3/${MAVEN_VERSION}/binaries/apache-maven-${MAVEN_VERSION}-bin.zip -O /tmp/maven.zip && \
    unzip -q /tmp/maven.zip -d /usr/share && \
    ln -s /usr/share/apache-maven-${MAVEN_VERSION} ${MAVEN_HOME} && \
    rm /tmp/maven.zip


ENV PATH="${MAVEN_HOME}/bin:${PATH}"

WORKDIR /app

RUN git clone ${SYNC_GATEWAY_REPO} ./
RUN --mount=type=cache,target=/root/.m2 mvn dependency:go-offline


RUN git clone ${SYNC_PROTO_REPO} ./proto  \
    && buf dep update proto && buf generate && mvn clean package -DskipTests

RUN mv target/*-SNAPSHOT.jar /app/app.jar  \
    && mv /app/src/main/resources/application.properties ./  \
    && mv /app/src/main/resources/logback-spring.xml ./  \
    && rm -rf src && rm -rf target

FROM eclipse-temurin:21-jre-alpine AS runner

WORKDIR /app
COPY --from=builder /app/*  ./
COPY --from=builder /app/application.properties  ./
COPY --from=builder /app/logback-spring.xml  ./


ENTRYPOINT ["java", "-jar", "app.jar", "--spring.config.location=/app/application.properties", "--logging.config=/app/logback-spring.xml"]
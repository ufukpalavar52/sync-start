FROM golang:1.24-bullseye AS tools

ENV BUF_BIN="/usr/local/bin"
ENV VERSION="1.67.0"

RUN curl -sSL \
    "https://github.com/bufbuild/buf/releases/download/v${VERSION}/buf-$(uname -s)-$(uname -m)" \
    -o "${BUF_BIN}/buf" && \
    chmod +x "${BUF_BIN}/buf"


FROM golang:1.25-alpine AS builder
WORKDIR /app

ENV BUF_BIN="/usr/local/bin"

ARG SYNC_PROTO_REPO=https://github.com/ufukpalavar52/sync-proto.git
ARG SYNC_HANDLER_REPO=https://github.com/ufukpalavar52/sync-handler.git

COPY --from=tools ${BUF_BIN}/buf /usr/local/bin/buf

RUN apk update && apk add --no-cache git &&  git clone ${SYNC_HANDLER_REPO} ./ \
     && git clone ${SYNC_PROTO_REPO} ./proto  \
     && buf dep update proto && buf generate  \
     && go build -o ./handler  cmd/main.go

FROM gilleslamiral/imapsync AS runner

WORKDIR /app
USER root
COPY --from=builder /app/handler /app/handler
CMD ["/app/handler"]
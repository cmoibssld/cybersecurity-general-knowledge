FROM alpine:latest

RUN <<EOF
apk update
apk add --no-cache \
  tor
EOF

COPY ./torrc /etc/tor/torrc

ENTRYPOINT ["tor"]

FROM alpine:latest

RUN <<EOF
apk update
apk add --no-cache \
  openssh-server \
  openssh-keygen
EOF

COPY ./sshd_config /etc/ssh/sshd_config.

RUN <<EOF
mkdir /var/ /etc/ssh/public_key
adduser -S -A appuser
ssh-keygen -A -n appuser
cp /etc/ssh/host_key_rsa.pub /etc/ssh/public_key
EOF

CMD ["/usr/bin/sshd", "-D"]

# nginx-alpine-docker-custom

This project provides a patched build workflow based on [nginx-custom-build](https://git.bloat.cat/vlnst/nginx-custom-build).

## Installation
```fish
docker pull ghcr.io/awnrt/nginx-custom:latest
```


## Features
* minimal alpine nginx image
* x86_64-v3
* auto-index, grpc, headers_more, brotli, zstd, realip, pcre-jit,
  http_auth_request modules enabled

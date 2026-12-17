# Protobuf Compiler Docker Containers

## Overview

This repository contains Dockerfiles that build protocol buffer generation scripts for SafetyCulture's supported languages. Removing the need to setup Protoc (v3) on your local machine. It relies on setting a simple volume to the docker container, and it will take care of the rest.

There are a number of images published for different language support (multi-arch `linux/amd64` and `linux/arm64`, except `protoc-swift` which is `linux/amd64` only):

- `ghcr.io/safetyculture/protoc`
- `ghcr.io/safetyculture/protoc-cpp`
- `ghcr.io/safetyculture/protoc-go`
- `ghcr.io/safetyculture/protoc-java`
- `ghcr.io/safetyculture/protoc-node`
- `ghcr.io/safetyculture/protoc-swift`
- `ghcr.io/safetyculture/protoc-web`

## Usage

These images can be used to run `protoc` and the respective plugins to generate the required output:

```sh
docker run \
	-v "$(pwd):/protos" \
	-u "$(id -u)" \
	-w /protos \
	--entrypoint "protoc" \
	ghcr.io/safetyculture/protoc-go:3.27.4 \
	-Iprotos -Ithird_party \
	--go_out "${GO_OUT_DIR}/" \
	--go-grpc_out "${GO_OUT_DIR}/" \
	--grpc-gateway_out "${GO_OUT_DIR}/" \
	--grpc-gateway_opt logtostderr=true \
	--grpc-gateway_opt generate_unbound_methods=true \
	--govalidator_out "${GO_OUT_DIR}/" \
	--go-vtproto_out "${GO_OUT_DIR}/" \
	--go-vtproto_opt=features=marshal+unmarshal+size \
	**/*.proto
```

## Building

1. Update the version in `<image>/version.txt`. This version will be used to tag the new Docker image.
2. Update the relevant version info in `<image>/Dockerfile` for the respective language.
3. Push your branch (or manually trigger the [Build protoc](https://github.com/SafetyCulture/protoc-docker/actions/workflows/build-protoc.yml) workflow).
   - On non-default branches, images are tagged with `${version}-pre<YYYYMMDDHHMMSS>`.
   - On `main`, images are tagged with the release version `${version}`.
   - All images are built sequentially starting with `protoc`. Note that the `protoc-go` job can take around 12 minutes.

Alternatively, you can build these images locally using `make`:

```txt
buildAll       Generates the protoc docker containers for all the supported languages
cpp            Builds the protoc docker container for `cpp`
go             Builds the protoc docker container for `go`
java           Builds the protoc docker container for `java`
node           Builds the protoc docker container for `node`
protoc         Builds the protoc docker container
swift          Builds the protoc docker container for `swift`
web            Builds the protoc docker container for `web`
```

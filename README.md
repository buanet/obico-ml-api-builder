# Obico ML API Image

> [!IMPORTANT]
> This project is no longer maintained and the repository will be archived soon. Obico now provides official prebuilt ML API images, so there is no need to maintain a separate image anymore.
>
> The existing images at `ghcr.io/buanet/obico-ml-api` will remain available, but there will be no further builds, updates or security fixes. Please switch to one of the official images.

## :rocket: Migration to the official image

For most users, including [Bambuddy](https://github.com/maziggy/bambuddy) users, the official CPU image is the recommended replacement:

- CPU (amd64/arm64): `ghcr.io/thespaghettidetective/obico-ml-api-cpu:release`
- NVIDIA GPU (amd64): `ghcr.io/thespaghettidetective/obico-ml-api-gpu:release`

If you are using Docker Compose with Bambuddy on the same Docker network, a CPU-based setup could look like this:

```yaml
services:
  ml-api:
    image: ghcr.io/thespaghettidetective/obico-ml-api-cpu:release
    container_name: ml-api
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://127.0.0.1:3333/hc/"]
      start_period: 140s
      interval: 30s
      timeout: 10s
      retries: 3
```

Keep your existing Docker network configuration so Bambuddy can reach the API on port 3333 and the API can reach Bambuddy's snapshot URLs. You can remove the custom `command` from the old example, as the official image already provides the startup command. Use `curl` instead of `wget` in the healthcheck.

After changing the image, recreate the container and check that failure detection still works. The CPU image uses ONNX, so detection scores may differ from the old image.

For configuration, GPU requirements, other platforms and authentication, see the [official Obico ML API documentation](https://github.com/TheSpaghettiDetective/obico-server/tree/release/ml_api). For Bambuddy integration, see the [Bambuddy docs](https://wiki.bambuddy.cool/features/failure-detection/).

## :information_source: About this project

This repository provided an unofficial prebuilt Docker image for the `ml_api` service from [TheSpaghettiDetective/obico-server](https://github.com/TheSpaghettiDetective/obico-server), built for `linux/amd64`.

Thanks to the Obico team for providing official images!

## :copyright: License

The build automation in this repository is licensed under the MIT License. See [LICENSE](LICENSE) for details. The Obico server and model are licensed under the [GNU Affero General Public License v3.0](https://github.com/TheSpaghettiDetective/obico-server/blob/release/LICENSE).

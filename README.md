# nvcr-apptainer

Build pinned Apptainer/Singularity SIF images from NVIDIA NGC Docker images.

The first image target is NVIDIA CUDA DL Base:

```text
docker://nvcr.io/nvidia/cuda-dl-base:25.02-cuda12.8-devel-ubuntu24.04
```

The GitHub Action converts the Docker image to a SIF on GitHub-hosted runners
and uploads the SIF plus SHA256 checksum as workflow artifacts.

When the workflow runs for a tag, or when `upload_release=true` is selected for
a manual run, the release upload uses split parts. This avoids the practical
size limits and browser handling problems of very large single release assets.

## Manual Build

Run the workflow manually from GitHub Actions:

1. Open **Actions**.
2. Select **Build Apptainer SIF**.
3. Run workflow.
4. Keep the default image target or provide another target from `images/*.env`.

## Release Build

Create and push a tag:

```bash
git tag cuda-dl-base-25.02
git push origin cuda-dl-base-25.02
```

The workflow will upload artifacts and attach the SIF plus checksum to the
matching GitHub Release as split parts.

Reassemble a release download with:

```bash
cat cuda-dl-base_25.02-cuda12.8-devel-ubuntu24.04.sif.part-* \
  > cuda-dl-base_25.02-cuda12.8-devel-ubuntu24.04.sif
sha256sum -c cuda-dl-base_25.02-cuda12.8-devel-ubuntu24.04.sif.sha256
```

## NGC Credentials

Public NGC images usually work without credentials. If a pull requires an NGC
API key, add a repository secret named `NGC_API_KEY`; the workflow will use it
automatically.

## Adding Images

Add another `images/<name>.env` file:

```bash
IMAGE_NAME=my-image
SOURCE_URI=docker://nvcr.io/nvidia/example:tag
SIF_NAME=my-image_tag.sif
```

Then run the workflow with `image_file=images/<name>.env`.

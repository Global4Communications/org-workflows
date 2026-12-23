# org-workflows

Reusable GitHub Actions workflows shared across G4C projects. Call them with
`uses:` rather than copying the steps, so a fix lands everywhere at once.

## php-ci.yml

Runs PHPCS, PHPStan, Behat and PHPUnit on a pull request, skipping whatever the
repo has no config file for. PHPUnit is run via `vendor/bin/phpunit`, so the
repository's Composer constraints decide the version under test.

```yaml
name: CI

on:
  pull_request:
  workflow_dispatch:

jobs:
  php:
    uses: Global4Communications/org-workflows/.github/workflows/php-ci.yml@main
    secrets:
      webservices_pat: ${{ secrets.WEBSERVICES_PAT }}
```

## docker-build-push.yml

Builds an image and pushes it to GHCR. Copy this whole file into
`.github/workflows/build-docker-image.yml` and uncomment what you need.

```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [main]
    paths-ignore: ['**.md']
  pull_request:
    branches: [main]
    paths-ignore: ['**.md']
  workflow_dispatch:

jobs:
  build:
    uses: Global4Communications/org-workflows/.github/workflows/docker-build-push.yml@main
    ## Publishing uses this repo's GITHUB_TOKEN. Keep the GHCR package linked
    ## to this repo with default access settings.
    permissions:
      contents: read
      packages: write
    secrets:
      webservices_pat: ${{ secrets.WEBSERVICES_PAT }}
    ## Everything below is optional and shows the defaults. Drop one "# " to
    ## enable a line; the ## notes stay comments.
    # with:
    #   ## The image is <registry>/<owner>/<name>, so an image is named after
    #   ## its repo. Override any one of the three on its own.
    #   registry: ghcr.io
    #   owner: global4communications
    #   name: ${{ github.event.repository.name }}
    #
    #   ## Tag family, for a second image built from the same repo. 'staging'
    #   ## gives staging, staging-<commit> and staging-pr-<n>.
    #   variant: ''
    #
    #   ## Build another repo's code; it lands in src/, this repo keeps the
    #   ## Dockerfile. Pair with context: src.
    #   source_repo: Global4Communications/portal_res
    #   ref: upgrade/php85-laravel13
    #   context: src
    #
    #   ## Prefer moving the file to the repo root over setting this.
    #   dockerfile: Dockerfile
    #
    #   ## Runs after the build, before the push. $IMAGE_REF is the built image.
    #   smoke_command: docker run --rm --user 2001:2001 "$IMAGE_REF" php artisan --version
    #
    #   ## One KEY=value per line.
    #   build_args: |
    #     ASSET_URL=https://www.hometelecom.co.uk/shop
```

### Tags

| Trigger | Tags pushed |
| --- | --- |
| push to main / manual run | `latest`, `<commit8>-<run>` |
| pull request | `pr-<number>`, `<commit8>-<run>` |

A PR only ever moves its own `pr-<number>` tag, so it cannot overwrite what
consumers track. The `<commit8>-<run>` tag is immutable — pin a deployment to it,
or roll back to it. A re-run adds `-<attempt>`. The run summary shows the tag.

Every build pulls the base image fresh with no layer cache, so a rebuilt base
(PHP patch release) is always picked up. The image is pushed only after the
optional smoke test passes. `sha_tag` and `digest` are exposed as outputs so a following job can
deploy exactly the build that just ran.

### Build metadata

`BUILD_COMMIT`, `BUILD_TIMESTAMP` and `BUILD_RUN` are always passed as build args
and set as OCI labels, so any image can be identified with
`docker buildx imagetools inspect` without pulling it. Dockerfiles that don't
declare the args are unaffected.

Web apps should also serve them at `/version.txt`, so the running build can be
checked over HTTP. This has to live in the Dockerfile — only the app knows where
its document root is. Put it in the **last** layer, or the changing values
invalidate the `composer install` layer every build:

```dockerfile
ARG BUILD_COMMIT=unknown
ARG BUILD_TIMESTAMP=unknown
ARG BUILD_RUN=unknown
RUN printf 'commit: %s\nbuilt:  %s\nrun:    %s\n' \
        "$BUILD_COMMIT" "$BUILD_TIMESTAMP" "$BUILD_RUN" \
        > /var/www/html/public/version.txt \
    && chown phpapp:phpapp /var/www/html/public/version.txt
```

Pass `version` to push a release tag such as `v1.0.0` in place of `latest`; the
build also receives it as `BUILD_VERSION`.

Deployment is deliberately not part of this workflow — it differs too much
between apps (terraform pin, `az` sitecontainer update, restart-to-pull) to be
worth a pile of conditional inputs. Apps released from a GitHub release use
`app-service-release.yml` below.

## app-service-release.yml

Pilot. Builds the image for a GitHub release, deploys it to an Azure App Service
running in sitecontainers mode, and passes once the app serves the new version.
Azure sign-in uses OIDC, so there is no Azure secret to store. Terraform writes the
caller into each app's repo, with the app's own values filled in:

```yaml
name: Release

on:
  release:
    types: [published]
  workflow_dispatch:

jobs:
  release:
    uses: Global4Communications/org-workflows/.github/workflows/app-service-release.yml@main
    permissions:
      contents: read
      packages: write
      id-token: write
    with:
      environment: staging
      app_name: example-app-service
      resource_group: example-rg
      client_id: 00000000-0000-0000-0000-000000000000
      tenant_id: 00000000-0000-0000-0000-000000000000
      subscription_id: 00000000-0000-0000-0000-000000000000
    secrets:
      webservices_pat: ${{ secrets.WEBSERVICES_PAT }}
```

- Release tags look like `v1.0.0`, and the image gets the same tag.
- The app must serve `/version.txt` with a `version: <tag>` line, written from the
  `BUILD_VERSION` build arg.
- To roll back, run the workflow by hand and choose the older release's tag, or re-run
  that release's workflow (GitHub allows this for 30 days). The existing image is
  redeployed, not rebuilt.

## static-web-app-deploy.yml

Uploads a plain HTML site to an Azure Static Web App. A push to `main` updates
the live site. A pull request gets a temporary preview URL, removed when the PR
closes. Start new sites from
[static-site-template](https://github.com/Global4Communications/static-site-template),
which already has this caller.

```yaml
name: Deploy to Azure Static Web Apps

on:
  push:
    branches: [main]
  pull_request:
    types: [opened, synchronize, reopened, closed]
    branches: [main]

jobs:
  deploy:
    uses: Global4Communications/org-workflows/.github/workflows/static-web-app-deploy.yml@main
    secrets:
      token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
```

`app_location` defaults to `src`.

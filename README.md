# Playwright Drupal tests

[![Publish Docker image](https://github.com/mogtofu33/playwright-drupal-tests/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/mogtofu33/playwright-drupal-tests/actions/workflows/docker-publish.yml)

CI image for running Playwright end to end tests against Drupal, based on
`drupalci/php-8.5-ubuntu-apache`.

`ghcr.io/mogtofu33/playwright-drupal-tests`

## What it provides

- PHP, Apache and Composer, from the Drupal CI base image.
- Node and npm.
- Playwright browsers, preinstalled at `/var/www/pw-browsers`. Consume them by
  setting `PLAYWRIGHT_BROWSERS_PATH=/var/www/pw-browsers` in the job.

The image also carries `@playwright/test` itself, but a consuming project should
install its own from its lockfile: blob reports are version bound, so every job
in a sharded run has to resolve the same version.

## The version contract

`ARG PLAYWRIGHT_VERSION` in the `Dockerfile` decides which browser revisions are
baked in. Playwright pins browser builds per version, so if a project's
lockfile moves ahead of this image, `npx playwright install` finds no matching
revision and downloads a few hundred MB in every job, silently.

So: bump `PLAYWRIGHT_VERSION` and the project's lockfile together. The image
sets `PLAYWRIGHT_IMAGE_VERSION` to the version it bakes: a consuming job
compares it with `npx playwright --version` and fails on a mismatch, instead of
downloading quietly.

## Tags

Each push to `main` publishes the image under the Playwright version it bakes.
Pin that tag in CI, and bump it with the lockfile:

| Tag | Moves | Use for |
|---|---|---|
| `<playwright version>`, e.g. `1.66.1` | only on a rebuild of the same version | CI |
| `main` | every push to main | local experiments |
| `sha-<commit>` | never | reproducing an old run |

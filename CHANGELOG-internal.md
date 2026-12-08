## Unreleased

## v1.21.1-internal-0.2.0

### Changed

- All buildspecs now fail fast if `.terraform.lock.hcl` is missing and run `terraform init -lockfile=readonly`, so the committed lock file is required and never rewritten at build time (OSS and TFC/TFE paths).
- Stopped git-ignoring `.terraform.lock.hcl` in this repo and the sample customization repos.

## v1.21.1-internal-0.1.1

### Fixed

- PET-5010: Fixed execution logic of pre|post-api-helpers.sh

## v1.21.1-internal-0.1.0

### Added

- PET-4971|PET-4923: Install Aikido safe-chain in every buildspec that runs pip.
- PET-1282: Manual approval stage for customizations pipelines.

# DigitalOcean Spaces Static Website Deployment

## Blueprint deployment

Copy `inputs-DIGITALOCEAN-STATIC-ENV.yaml` into the environment's application configuration. The existing provider-specific Blueprint job selects this module and supplies `release_name`, `settings`, and the prepared `artifact`.

Pin the repository root, for example `git::https://github.com/cloudopsworks/terraform-module-digitalocean-spaces-static-site-deploy.git?ref=<approved-release>`. Use the existing target directory, backend key, release identity, and provider configuration when switching from the earlier application-deploy repository. This source move does not add a Terraform module nesting level or rename existing resources.

The caller must stage absolute application artifact paths, configure the backend and providers, and give the deployment identity only the needed permissions. Do not commit credentials or sensitive settings.

## Prerequisites and ownership

Set `settings.region` (for example `nyc3`) and `settings.bucket` to an existing dedicated bucket. The `settings.key_prefix` defaults to the release name. Overlapping Terraform states can overwrite/delete the same keys. `settings.public_read` is opt-in and applies only to these objects. Bucket policies, CDN, DNS, redirects, and SPA routing remain external.

Supply an absolute staged `artifact.static_dir` containing `index.html`. Blueprint validates extraction paths and symlinks, and verifies the same bytes are available for saved-plan apply. ETags track content changes and SHA-256 is recorded in metadata. Deleting an owned key also deletes its versions for versioned buckets, but not the bucket or siblings. Supply `SPACES_ACCESS_KEY_ID` and `SPACES_SECRET_ACCESS_KEY` securely and use separate credentials for state. See the [Terraform Spaces object resource](https://docs.digitalocean.com/reference/terraform/reference/resources/spaces_bucket_object/).

DigitalOcean Functions, API gateway policies, and device testing are unsupported.

## Standalone Terragrunt

Blueprint consumers should not scaffold a second deployment. To generate a separate Terragrunt unit in an existing platform hierarchy, run:

```sh
terragrunt scaffold 'github.com/cloudopsworks/terraform-module-digitalocean-spaces-static-site-deploy?ref=<approved-release>'
```

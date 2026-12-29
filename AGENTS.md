# Notes for agents

## Check the `iam` module by hand

`control-tower-roles.tf` uses `terraform-aws-modules/iam/aws` three times, pinned to an exact version. Renovate skips it on purpose, because a new version can change what this module creates.

Check for a newer version when you work in this repo or review the monthly Renovate PR:

```sh
grep -A1 'terraform-aws-modules/iam/aws' control-tower-roles.tf
gh release view -R terraform-aws-modules/terraform-aws-iam --json tagName,publishedAt
```

If there is a newer version, tell the maintainer. Don't add the update to another PR. To update it:

1. Read the release notes for every version in between.
2. Change the version in `control-tower-roles.tf`.
3. Compare plans from before and after the change. Report every resource that is added, changed, replaced or destroyed.
4. Run `tofu test` and `pre-commit run --all-files`, which also updates the README.
5. Open a PR with the plan differences and a CHANGELOG entry.

Callers get the update only through a new release. Ask the maintainer before you merge, tag or release.

## Rules

- This repo is public. Never name a client, a client project, an account ID or a private repo.
- Keep `required_version` and the provider ranges wide, so that callers can choose.

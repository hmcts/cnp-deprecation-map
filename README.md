# cnp-deprecation-map

The central list of dependency versions and deprecation deadlines for CNP pipelines.

The Jenkins (`cnp-jenkins-library`) and Azure DevOps (`cnp-azuredevops-libraries`) pipeline libraries read
[`nagger-versions.yaml`](nagger-versions.yaml) on every build. Their **nagger** checks compare it with the repo being
built: they warn before a deadline and can fail the build after it.

> **Changes take effect immediately.** Both libraries read the `master` branch at build time, so a merge reaches every
> CNP pipeline on the next build. There's no release step.

## What's in the file

| Section | Checks | Typical fields |
| --- | --- | --- |
| `terraform` | Minimum Terraform and provider versions | `version`, `maximum_version`, `date_deadline`, `release_api` |
| `terraform_provider_maximum_versions` | The newest provider version pipelines may use | `version` |
| `terraform_modules` | Module refs that must be moved off, such as temporary branches | `pattern`, `version`, `date_deadline` |
| `helm` | Minimum chart versions | `version`, `date_deadline`, `release_api` |
| `gradle`, `java`, `nodejs`, `npm` | Minimum library, runtime and package versions | `version`, `date_deadline`, `message` |
| `acr` | References to old container registries | `pattern`, `new_registries`, `date_deadline` |
| `jenkins` | Custom `@Library` branches or versions | `pattern`, `version`, `date_deadline` |
| `service_connections` | Legacy ADO service connections and their replacements | `identity_type`, `date_deadline`, `replacements` |
| `database` | Database engine versions and SKUs | `version` / `sku`, `date_deadline`, `message` |

## Making a change

1. Edit `nagger-versions.yaml` on a branch. Copy the layout of an existing entry in the same section. The field names
   must match exactly what the consuming library expects.
2. Set `date_deadline` to a real date in `YYYY-MM-DD` format. Give teams enough notice: at least a few weeks for routine
   upgrades, and less only for security fixes.
3. Add a `message` that tells teams what to do (for example, "Upgrade to PostgreSQL 15 or later"). Link to the guidance
   or Jira ticket.
4. To give one repo more time, add an exception instead of moving the deadline for everyone:

   ```yaml
   exceptions:
     - repo: "https://github.com/hmcts/<repo>"
       date_deadline: "YYYY-MM-DD"
   ```

5. Raise a PR. `@hmcts/platform-operations` must approve it (see CODEOWNERS). Mention the change in
   `#platops-build-notices` so teams know before their builds start warning.

## Automated updates

- Renovate keeps the version numbers in this file current.
- The `dependencies-update` workflow runs `scripts/dependency-versions.sh` on the 1st of each month. It checks
  `release_api` endpoints for newer releases.

Review these PRs like any other change. Raising a minimum `version` can start warnings, or failures, across the estate.

## Be careful

- **A bad entry affects every team.** A past `date_deadline`, a version that's too high, or invalid YAML can fail builds
  across CNP. Check the YAML and dates before merging.
- **Dates must be ISO format (`YYYY-MM-DD`).** The libraries parse them as dates, so free text like `June 2027` can break
  the check.
- **`pattern` fields are regular expressions.** Keep them specific so they don't match unrelated branches or registries.
- **Don't delete an entry while repos still match it** unless you mean to stop nagging them. Remove it once the migration
  is complete.
- **Use exceptions sparingly.** Give each one an end date and record the reason or ticket in the PR.

## Related

- [cnp-jenkins-library](https://github.com/hmcts/cnp-jenkins-library): `DeprecationConfig.groovy` and the `warnAbout*`
  steps
- [cnp-azuredevops-libraries](https://github.com/hmcts/cnp-azuredevops-libraries): `terraform-version-checker` and
  `service-connection-deprecation-checker` steps

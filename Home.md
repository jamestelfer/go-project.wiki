# Creating a new project from go-project

These instructions are for an agent. Follow them in order to create a new Go command-line repository from [`jamestelfer/go-project`](https://github.com/jamestelfer/go-project). The new repository receives the template's files without its history, with every occurrence of `go-project` replaced by the new name.

Do not mark `go-project`, or the new repository, as a GitHub template repository.

## Inputs

Ask the user for both values before running anything. Do not guess either one.

| Value | Variable | Rules |
| ----- | -------- | ----- |
| Repository name | `NAME` | Lowercase letters, digits and hyphens. Must start with a letter. Becomes the repository, module, binary, Homebrew cask and Nix package name. |
| Visibility | `VISIBILITY` | `public` or `private`. |

Reject a name that fails this check, and ask again:

```sh
[[ "${NAME}" =~ ^[a-z][a-z0-9-]*$ && "${NAME}" != *- ]] || echo "invalid name: ${NAME}"
```

Confirm that the repository does not exist yet. The command must fail:

```sh
gh repo view "jamestelfer/${NAME}"
```

### Fixed values

| Variable | Value |
| -------- | ----- |
| `OWNER` | `jamestelfer` |
| `TEMPLATE` | `go-project` (both the source repository and the token being replaced) |
| Default branch | `main` |

### Local tools

`gh` (signed in as `jamestelfer`), `git`, `mise`, `awk`, `jq` and `tar`. Run `mise install` in the new working copy to get `go`, `just`, `golangci-lint` and `goreleaser`.

### GitHub Free limits on private repositories

The `jamestelfer` account is on GitHub Free. Private repositories on Free do not support rulesets or environment deployment branch policies. Skip the steps marked **public only** when `VISIBILITY` is `private`, and tell the user they were skipped.

## 1. Create and clone the repository

```sh
OWNER=jamestelfer
TEMPLATE=go-project
gh repo create "${OWNER}/${NAME}" "--${VISIBILITY}" --clone
cd "${NAME}"
```

The clone is empty. `gh` warns that an empty repository was cloned; this is expected.

## 2. Copy the template files

Download the template's default branch as a tarball and extract it into the working copy.

```sh
gh api "repos/${OWNER}/${TEMPLATE}/tarball" | tar -xz --strip-components=1
```

Confirm the files are present, and that `.git` is the new repository's:

```sh
ls -A
git remote get-url origin   # https://github.com/jamestelfer/<NAME>.git
```

## 3. Replace the project name

Run this script from the working copy root. It replaces every `go-project` with `NAME` in every text file. Use it exactly as written.

```sh
replace_literal() {
  local file="$1"
  awk -v from="${TEMPLATE}" -v to="${NAME}" '
    {
      out = ""
      rest = $0
      while ((i = index(rest, from)) > 0) {
        out = out substr(rest, 1, i - 1) to
        rest = substr(rest, i + length(from))
      }
      print out rest
    }
  ' "${file}" > "${file}.tmp" && cat "${file}.tmp" > "${file}" && rm "${file}.tmp"
}

grep -rIlF --exclude-dir=.git "${TEMPLATE}" . | while IFS= read -r file; do
  replace_literal "${file}"
done
```

Check for anything left over. Both commands must print nothing:

```sh
grep -rnF --exclude-dir=.git "${TEMPLATE}" .
find . -path ./.git -prune -o -name "*${TEMPLATE}*" -print
```

Some names cannot be found with a literal search. Check these by hand:

- `README.md` and `cmd/cli/main.go` describe the tool as "A Go command line project". Ask the user for a one-line description and use it there, and in the `description` fields of `.goreleaser.yaml`.
- `.release-please-manifest.json` must contain `{ ".": "0.0.0" }`, so the first release uses `initial-version` from `release-please-config.json`.
- Snapshot files under `__snapshots__` hold expected command output. Regenerate them with `just snapshots`, and review the diff.

## 4. Verify the build

```sh
mise install
just verify
```

All of fmt, build, lint and test must pass. `dist/<NAME>` must exist. Fix any failure before you continue.

## 5. Make the first commit and push

Push the initial commit before step 7. After step 7, `main` accepts pull requests only.

```sh
git add -A
git commit -m "feat: initial project from go-project"
git branch -M main
git push -u origin main
```

The `feat:` type means release-please opens a `0.1.0` Release PR. The first `release-please` run fails until the trust policies from step 6 are merged. Re-run it afterwards (step 10).

## 6. Add the octo-sts trust policies

The workflows mint keyless tokens through octo-sts. The shared workflows in `chinmina/.github` look up three trust policies by name, in the repository owner's `.github` repository:

| Identity | File in `jamestelfer/.github` | Used by | Action |
| -------- | ----------------------------- | ------- | ------ |
| `release-please-<NAME>` | `.github/chainguard/release-please-<NAME>.sts.yaml` | `release-please.yml`, `automation` environment | Create |
| `release-<NAME>` | `.github/chainguard/release-<NAME>.sts.yaml` | `release.yml`, `release` environment | Create |
| `release-tap` | `.github/chainguard/release-tap.sts.yaml` | `release.yml`, writes to `homebrew-tap` and `nixpkgs` | Edit |

Use these file names exactly.

1. Read the repository's OIDC subject prefix. The `jamestelfer` account uses immutable subjects, which carry the owner and repository IDs. Use the prefix the API returns.

   ```sh
   SUB_PREFIX="$(gh api "repos/${OWNER}/${NAME}/actions/oidc/customization/sub" --jq .sub_claim_prefix)"
   REPO_ID="$(gh api "repos/${OWNER}/${NAME}" --jq .id)"
   echo "${SUB_PREFIX}"   # repo:jamestelfer@792299/<NAME>@<REPO_ID>
   ```

   The prefix must match `repo:jamestelfer@792299/${NAME}@${REPO_ID}`. If it does not, stop and report the output to the user.

2. Clone `jamestelfer/.github` into a separate directory, and create a branch.

   ```sh
   gh repo clone jamestelfer/.github "../dotgithub-${NAME}"
   cd "../dotgithub-${NAME}"
   git switch -c "trust/${NAME}"
   ```

3. Create the release-please policy. Write the file exactly as shown, with no other keys.

   ```sh
   cat > ".github/chainguard/release-please-${NAME}.sts.yaml" <<EOF
   issuer: https://token.actions.githubusercontent.com
   subject: ${SUB_PREFIX}:environment:automation
   claim_pattern:
     ref: 'refs/heads/main'

   permissions:
     contents: write
     pull_requests: write

   repositories:
     - ${NAME}
   EOF
   ```

4. Create the release policy.

   ```sh
   cat > ".github/chainguard/release-${NAME}.sts.yaml" <<EOF
   issuer: https://token.actions.githubusercontent.com
   subject: ${SUB_PREFIX}:environment:release
   claim_pattern:
     ref: '^refs/tags/v.*\$'

   permissions:
     contents: write

   repositories:
     - ${NAME}
   EOF
   ```

   The `\$` writes a literal `$` into the file. Confirm the line reads `ref: '^refs/tags/v.*$'`.

5. Edit `.github/chainguard/release-tap.sts.yaml` to add the repository to both alternations. Change two lines and nothing else:

   - In `subject_pattern`, insert `|<NAME>@<REPO_ID>` immediately before `):environment:release$'`.
   - In `claim_pattern.repository`, insert `|<NAME>` immediately before `)$'`.

   For example, adding `my-tool` with ID `1500000000` changes the lines from:

   ```yaml
   subject_pattern: '^repo:jamestelfer@792299/(dollop@1248224100|relic@1227317861):environment:release$'
     repository: '^jamestelfer/(dollop|relic)$'
   ```

   to:

   ```yaml
   subject_pattern: '^repo:jamestelfer@792299/(dollop@1248224100|relic@1227317861|my-tool@1500000000):environment:release$'
     repository: '^jamestelfer/(dollop|relic|my-tool)$'
   ```

   The real lines list more repositories. Keep every existing entry. Leave `permissions` and `repositories` unchanged.

6. Check the change. The diff must show two new files and exactly two changed lines in `release-tap.sts.yaml`.

   ```sh
   git status --short
   git diff -- .github/chainguard/release-tap.sts.yaml
   grep -cF "${NAME}@${REPO_ID}" .github/chainguard/release-tap.sts.yaml   # 1
   grep -cF "|${NAME})" .github/chainguard/release-tap.sts.yaml            # 1
   ```

7. Commit, push, and open a PR with the `gh:pull-request` skill. Use the title `feat: add trust policies for <NAME>`.

   ```sh
   git add .github/chainguard
   git commit -m "feat: add trust policies for ${NAME}"
   git push -u origin "trust/${NAME}"
   ```

8. Give the user the PR link and ask them to merge it. Releases fail with an octo-sts exchange error until it is merged.

## 7. Apply the standard repository configuration

**Public only.** Skip this step for a private repository.

Clone `chinmina/.github-private`, then run from its root:

```sh
./configuration/repository/apply-standard-config \
  --personal --pr-bypass-user jamestelfer "${OWNER}/${NAME}"
```

Confirm that three rulesets starting with `standard:` exist:

```sh
gh api "repos/${OWNER}/${NAME}/rulesets" --jq '.[].name'
```

## 8. Install the octo-sts App on the repository

The octo-sts App must have access to the new repository before it can mint tokens for it.

```sh
INSTALLATION_ID="$(gh api user/installations \
  --jq '.installations[] | select(.app_slug == "octo-sts") | .id')"
gh api --method PUT "user/installations/${INSTALLATION_ID}/repositories/${REPO_ID}"
```

If the call fails, ask the user to add the repository by hand: **Settings → Applications → Installed GitHub Apps → octo-sts → Configure → Repository access**.

Confirm access:

```sh
gh api "user/installations/${INSTALLATION_ID}/repositories" --paginate \
  --jq ".repositories[] | select(.name == \"${NAME}\") | .full_name"
```

## 9. Create the environments and enable immutable releases

The workflows run in the `automation` and `release` environments, and the trust policy subjects name them.

1. Create both environments. **Public only:** restrict `automation` to `main` and `release` to `v*` tags.

   ```sh
   for env in automation release; do
     gh api --method PUT "repos/${OWNER}/${NAME}/environments/${env}" \
       -F 'deployment_branch_policy[protected_branches]=false' \
       -F 'deployment_branch_policy[custom_branch_policies]=true'
   done
   gh api --method POST "repos/${OWNER}/${NAME}/environments/automation/deployment-branch-policies" \
     -f 'name=main' -f 'type=branch'
   gh api --method POST "repos/${OWNER}/${NAME}/environments/release/deployment-branch-policies" \
     -f 'name=v*' -f 'type=tag'
   ```

   On a private repository, create the environments without a policy:

   ```sh
   for env in automation release; do
     gh api --method PUT "repos/${OWNER}/${NAME}/environments/${env}"
   done
   ```

2. Confirm the environments exist. On a public repository, also confirm the policies:

   ```sh
   gh api "repos/${OWNER}/${NAME}/environments" --jq '.environments[].name'
   for env in automation release; do
     gh api "repos/${OWNER}/${NAME}/environments/${env}/deployment-branch-policies" \
       --jq ".branch_policies[] | \"${env}: \(.type) \(.name)\""
   done
   ```

   Expected policy output: `automation: branch main` and `release: tag v*`.

3. Enable immutable releases, and confirm:

   ```sh
   gh api --method PUT "repos/${OWNER}/${NAME}/immutable-releases"
   gh api "repos/${OWNER}/${NAME}/immutable-releases"   # "enabled":true
   ```

## 10. Re-run release-please and check CI

Run this after the trust policy PR from step 6 is merged.

```sh
RUN_ID="$(gh run list --repo "${OWNER}/${NAME}" --workflow release-please.yml \
  --limit 1 --json databaseId --jq '.[0].databaseId')"
gh run rerun "${RUN_ID}" --repo "${OWNER}/${NAME}"
gh run watch "${RUN_ID}" --repo "${OWNER}/${NAME}" --exit-status
gh pr list --repo "${OWNER}/${NAME}" --label "autorelease: pending"
```

The run succeeds, and a `0.1.0` Release PR is listed. Confirm that the `ci` run on `main` passed on all three operating systems:

```sh
gh run list --repo "${OWNER}/${NAME}" --workflow ci.yml --limit 1
```

## 11. Optional: require the CI checks

**Public only.** Run this after `ci.yml` has reported on `main`.

```sh
jq -n --args '{name: "extras: required status checks", target: "branch", enforcement: "active",
  bypass_actors: [], conditions: {ref_name: {include: ["~DEFAULT_BRANCH"], exclude: []}},
  rules: [{type: "required_status_checks", parameters: {
    strict_required_status_checks_policy: false, do_not_enforce_on_create: false,
    required_status_checks: [$ARGS.positional[] | {context: ., integration_id: 15368}]}}]}' \
  "Test (ubuntu-latest)" "Test (macos-latest)" "Test (windows-latest)" "Lint" \
  | gh api "repos/${OWNER}/${NAME}/rulesets" --method POST --input -
```

## 12. Report to the user

Summarise:

- The repository URL and its visibility.
- The trust policy PR link, and whether it is merged.
- Which steps were skipped because the repository is private.
- Anything that failed, with the command output.
- The Release PR link. Merging it publishes `v0.1.0` to GitHub Releases, `jamestelfer/homebrew-tap` and `jamestelfer/nixpkgs`.

## Shared pipeline requirements

The new repository needs no change in `chinmina/.github`. The template already meets the [repository configuration](https://github.com/chinmina/.github/blob/main/docs/reference/repository-configuration.md) requirements. Do not edit these, because the shared workflows depend on them:

| File | Required content |
| ---- | ---------------- |
| `.github/workflows/release-please.yml` | Calls `release-please.yml@verified-actions` with `token-source: octo-sts` and no `secrets:` block |
| `.github/workflows/release.yml` | Keeps this filename. Calls `goreleaser-release.yml@verified-actions` with `token-source: octo-sts` |
| `.github/workflows/pr-title.yml` | Job id `conventional-pr-title`, which produces the check that branch protection requires |
| `release-please-config.json` | `draft: true`, `force-tag-creation: true`, `include-component-in-tag: false` |
| `.goreleaser.yaml` | `release.draft`, `use_existing_draft` and `replace_existing_artifacts` set to `true`; `checksum.name_template: checksums.txt`; `commit_author.use_github_app_token: true` on the cask and the Nix recipe |
| `mise.toml` | Declares `go` and `goreleaser` |

The steps above cover the per-repository settings the pipeline needs:

| Setting | Step |
| ------- | ---- |
| Trust policies for `release-please-<NAME>`, `release-<NAME>` and `release-tap` | 6 |
| Standard repository configuration | 7 |
| octo-sts App access to the repository | 8 |
| `automation` and `release` environments | 9 |

The `jamestelfer` Actions policy allows all actions, which includes `chinmina/*`. Confirm it for the new repository:

```sh
gh api "repos/${OWNER}/${NAME}/actions/permissions" --jq .allowed_actions   # all
```

`homebrew-tap` and `nixpkgs` already exist and are shared by every tool. Do not create them.

## References

- [Adopting the release pipeline](https://github.com/chinmina/.github/blob/main/docs/guides/adopting-the-release-pipeline.md)
- [Repository configuration](https://github.com/chinmina/.github/blob/main/docs/reference/repository-configuration.md)
- [Trust policies](https://github.com/jamestelfer/.github/tree/main/.github/chainguard) in `jamestelfer/.github`

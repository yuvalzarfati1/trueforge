# Splitit release branches

Splitit deploys `splitit/v<version>` branches from the private repo `Splitit/Splitit.Trueforge`, tagged `splitit-v<version>` (with a `-<n>` suffix when a release is rebuilt). To deploy it, see [`SPLITIT-HOSTED.md`](SPLITIT-HOSTED.md). The public fork `yuvalzarfati1/trueforge` holds the same branches and is the source of upstream PRs. Each one is an upstream chart tag `charts/trueforge@<version>` with Splitit's fixes on top, one commit per fix. Drop a fix once upstream contains it.

## Fixes carried

| Fix                                                                              | Commit on `splitit/v0.189.0`                                         | Fork branch (upstream PR source)               | Upstream PR / issue                      | Drop when                        |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------- | ---------------------------------------- | -------------------------------- |
| Forward session ids (`x-tfg-*` headers) to non-TrueFoundry model providers       | `91381819` "Forward session ids to non-TrueFoundry model providers"  | `fix/forward-session-headers-custom-providers` | PR not opened yet                        | upstream release contains it     |
| Delete unused Daytona snapshots on environment delete and rebuild                | `9ba37ece` "Delete unused Daytona snapshots of sandbox environments" | `fix/delete-daytona-snapshots`                 | truefoundry/trueforge#1767 (issue #1540) | upstream release contains it     |
| Raise the Node heap for the Docker frontend build (heap OOM on smaller builders) | `68fdacd3` "Raise the Node heap for the Docker frontend build"       | none (Splitit only)                            | none                                     | upstream raises the limit itself |

Commits made after 0.189.0 carry `Splitit-Fix:` and `Upstream-Branch:` trailers, so `git log --grep '^Splitit-Fix:'` lists them.

## Making the next `splitit/v<version>`

1. Fetch upstream tags: `git fetch upstream --tags`.
2. Pick the chart tag, not the npm package tags: `charts/trueforge@<version>`, for example `charts/trueforge@0.190.0`.
3. Branch from it: `git switch --no-track -c splitit/v<version> 'charts/trueforge@<version>'`.
4. For each fix in the table, oldest first:
   - Check whether upstream already has it: `git merge-base --is-ancestor <upstream-merge-sha> HEAD`, or read the upstream PR. If it does, skip it and remove its row here.
   - Otherwise `git cherry-pick -x <commit from the previous splitit branch>`. If that conflicts, cherry-pick from the fix's fork branch, which tracks upstream `main`.
5. Copy this file over from the previous branch, update the commit column, and commit it.
6. Verify:
   - `pnpm install --frozen-lockfile`
   - `pnpm --filter @truefoundry/trueforge-core typecheck`
   - `pnpm --filter @truefoundry/trueforge typecheck`
   - `pnpm test:trueforge-core`
   - `pnpm test:trueforge`
   - `pnpm test:store:sqlite`
7. Build the image from the root `Dockerfile` (`linux/amd64`), and lint and package `charts/trueforge`.
8. Push only the branch: `git push -u origin splitit/v<version>`. Publishing the image and deploying are separate, manual steps.

pnpm is allowed in this fork (upstream is a pnpm workspace and PRs must keep `pnpm-lock.yaml`).

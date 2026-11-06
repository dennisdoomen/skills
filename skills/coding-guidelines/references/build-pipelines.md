### Nuke/C# build pipelines

- An unreferenced target can never use `Unlisted()`, as it would not make it available at all

### Dependency scanning

- Every build pipeline runs [PackageGuard](https://packageguard.org) over the whole repository to check the licenses of all NuGet and npm dependencies, transitive ones included. A denied license or package fails the build. Install it with `dotnet tool install PackageGuard --global`.
- The license policy lives in the repository, next to the code it governs. Create the first version with `packageguard init`, which suggests a policy based on the licenses you actually use, and review it like any other code change.
- Always produce the risk report as well: pass `--report-risk <folder>` to a known folder. It scores every package on legal, security and operational risk, and writes an HTML report and a SARIF file.
- Publish the HTML report as a build artifact and upload the SARIF file to code scanning (on GitHub, `github/codeql-action/upload-sarif`). Do this even when the scan fails (`if: always()` on GitHub Actions), because a failed build is exactly when you need the report.
- Run it non-interactively and fast: `--restore-interactive false`, `--use-caching` (and cache or commit the `.packageguard` folder), and a `GITHUB_API_KEY` secret to avoid GitHub's rate limits. For example:

  ```bash
  packageguard . --restore-interactive false --use-caching --report-risk PackageGuardReports/
  ```

- When a new rule produces more violations than you can fix at once, phase it in with `--treat-deny-as-warning`, a `warn` section, or risk exceptions with an `expiresOn` date. Never remove or skip the PackageGuard step to get a green build.

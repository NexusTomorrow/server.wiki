![guide, committed](https://img.shields.io/badge/guide-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749)

Running the test suite on your own machine, and running it in CI on GitHub's runners if you have write access to the repository. Why CI runs only when dispatched is on [Branches and workflow](Branches-and-workflow).

## Before you start

### What you'll have

Every test project's results, either in your terminal or as a `.trx` file from a CI run.

### What you need

- The .NET 10 SDK from the 10.0.4xx band. `global.json` pins `10.0.400` and takes the latest patch in that band.
- For the database tests: PostgreSQL 18, and `NEXUSTOMORROW_TEST_PG` set to a connection string for a role that can create databases and holds `pg_signal_backend`. Each test makes its own database and drops it afterwards, ending every connection to it first, an autovacuum worker's included, which only `pg_signal_backend` lets the role do. Without the variable those tests skip; set `NEXUSTOMORROW_TEST_PG_REQUIRED=1` to make them fail instead, as CI does.
- For CI runs: write access to [`NexusTomorrow/server`](https://github.com/NexusTomorrow/server) and the [GitHub CLI](https://cli.github.com/), signed in.

### How it works

The tests use xUnit v3 on Microsoft Testing Platform, which `global.json` names as the test runner. That's why `dotnet test` takes the solution through `--solution`, and why options for the test framework itself go after a `--`. Each project under `Tests/` builds to its own test application, except the two that support the rest, `NexusTomorrow.Testing` and `NexusTomorrow.Harness`. In CI, a PostgreSQL 18 service runs beside the tests, so the database tests and the [harness](Harness) scenarios always run there.

## Run them locally

### The whole suite

From the repository root:

```powershell
dotnet test --solution Source/NexusTomorrow.slnx
```

### One test class

Pass a filter through to the test applications, with `--ignore-exit-code 8` beside it:

```powershell
dotnet test --solution Source/NexusTomorrow.slnx -- --filter-class "*Srp6*" --ignore-exit-code 8
```

Every test application gets the filter, and one with no test that matches it exits with code 8, which fails the whole run. `--ignore-exit-code 8` lets those applications pass. Check the summary's `total` to see that the tests you meant to run ran, because a filter that matches nothing passes too.

> [!TIP]
> Filter to the class you're working on while you iterate, then run the whole suite once before you commit.

### The checks CI runs besides the tests

CI also checks formatting, commit messages, em dashes and wording, and that a Release build carries none of the Debug-only developer tools. To catch them before you push:

1. Build, then format the tree, and commit what it changes. The formatter needs the build first, because it loads the codec's source generator from the build output; without it, every generated member looks missing:

   ```powershell
   dotnet build Source/NexusTomorrow.slnx
   dotnet format Source/NexusTomorrow.slnx
   ```

2. Read your commit messages since `main`, and check each one has a blank second line and a headline of 72 characters or fewer with no full stop:

   ```powershell
   git log origin/main..HEAD --format="%h %s%n%b"
   ```

3. Check that no `.cs` or `.md` file you changed holds an em dash, or a word that says how a client fact was found rather than stating it. The `Em dashes` and `Method words` steps in `.github/workflows/test.yml` hold the exact checks.

4. If you changed the developer tools or anything they hook into, build in Release and run its checks:

   ```powershell
   dotnet build Source/NexusTomorrow.slnx --configuration Release
   dotnet test --solution Source/NexusTomorrow.slnx --configuration Release --no-build -- --filter-class "*ReleaseBuildTests*" --ignore-exit-code 8
   ```

## Run them in CI

### On a pushed branch

1. Dispatch the workflow on the branch, with any filter as `args`:

   ```powershell
   gh workflow run Tests --repo NexusTomorrow/server --ref dev -f args="--filter-class *Srp6*"
   ```

   Leave `args` out to run everything. A filter in `args` brings its own `--ignore-exit-code 8`, so test applications it leaves empty don't fail the run, and a run whose filter matches no test at all fails at the **Executed tests** step instead.
2. Find the run it started:

   ```powershell
   gh run list --repo NexusTomorrow/server --workflow Tests --branch dev --limit 1
   ```

3. Watch it to the end:

   ```powershell
   gh run watch <run id> --repo NexusTomorrow/server
   ```

4. Download the results. The workflow uploads them as `test-results` even when tests fail:

   ```powershell
   gh run download <run id> --repo NexusTomorrow/server --name test-results
   ```

### On work that isn't pushed yet

Push a throwaway copy, run it, and delete it afterwards:

1. Push your current commit as a `ci/` branch:

   ```powershell
   git push origin HEAD:ci/<topic>
   ```

2. Dispatch, watch and download as above, with `--ref ci/<topic>` and `--branch ci/<topic>`.
3. Delete the branch once you have the results:

   ```powershell
   git push origin --delete ci/<topic>
   ```

> [!IMPORTANT]
> Never merge from a `ci/` branch. It's a copy for one test run, and it's gone once the run is.

## Troubleshooting

### The SDK isn't found

`global.json` asks for the 10.0.4xx band. A 10.0.3xx SDK, or any earlier band, doesn't satisfy it. Install the latest 10.0.4xx SDK and run `dotnet --list-sdks` to check it's there. CI installs the same band; its runs so far resolve to 10.0.402.

### The run fails before the test step

There are no test results to download, so read the log: `gh run view <run id> --log-failed`. The failing step says which check stopped it.

| Step | Means | Fix |
|---|---|---|
| **Commit messages** | A commit since `main` has no blank second line, a headline over 72 characters, or a full stop at its end. The log names the commit | Reword it. A commit already on a shared branch can't be, so check before you push |
| **Em dashes** | A `.cs` or `.md` file holds an em dash. The log lists each line | Use a comma, a colon, parentheses or two sentences |
| **Method words** | A `.cs` or `.md` file says how a fact about the client was found. The log lists each line | State the fact as a fact, and leave out how it was found |
| **Build** | A compiler or analyser finding. Every warning is an error, style rules included, and a hot-path project also refuses its banned APIs | Fix it, or suppress the rule for that code with its reason, as `CONTRIBUTING.md` describes |
| **Format** | `dotnet format` would change something | Build, run `dotnet format Source/NexusTomorrow.slnx`, and commit the result |
| **Prepare PostgreSQL** | The test database's role or its password couldn't be set up | Dispatch the run again; if it fails the same way, read the step's log |

### The run fails at Executed tests

No test application ran a test, so the filter in `args` matched none. The step's log says how many result files it read and how many tests they executed. Check the filter's spelling and its wildcards, and dispatch again.

### A filtered run fails on your machine, though its tests passed

The output shows `Zero tests ran` for each test application the filter left empty. Each of those exits with code 8, and `dotnet test` fails the run on it. Add `--ignore-exit-code 8` after the filter, as [One test class](#one-test-class) shows. A CI dispatch adds it for you.

### The database tests skip locally

`NEXUSTOMORROW_TEST_PG` isn't set, or doesn't reach a PostgreSQL 18 server. Set it to a connection string for a role that can create databases and holds `pg_signal_backend`, and set `NEXUSTOMORROW_TEST_PG_REQUIRED=1` if you'd rather they fail than skip.

### My pull request shows no checks

The workflow doesn't run on pull requests. A maintainer dispatches it on your branch, or on a copy of it.

## Quick reference

| To | Run |
|---|---|
| **Format before committing** | `dotnet build Source/NexusTomorrow.slnx`, then `dotnet format Source/NexusTomorrow.slnx` |
| **Run everything locally** | `dotnet test --solution Source/NexusTomorrow.slnx` |
| **Run one class locally** | `dotnet test --solution Source/NexusTomorrow.slnx -- --filter-class "*Name*" --ignore-exit-code 8` |
| **Dispatch CI** | `gh workflow run Tests --repo NexusTomorrow/server --ref <branch>` |
| **Watch a run** | `gh run watch <run id> --repo NexusTomorrow/server` |
| **Get the results** | `gh run download <run id> --repo NexusTomorrow/server --name test-results` |
| **Read a failed build** | `gh run view <run id> --repo NexusTomorrow/server --log-failed` |

## Where the code lives

| Piece | Path |
|---|---|
| The SDK band and the test runner | `global.json` |
| The CI workflow, its checks and its PostgreSQL service | `.github/workflows/test.yml` |
| The test databases | `Tests/NexusTomorrow.Testing/PostgresTestDatabase.cs` |
| Suppressing a rule with its reason | `CONTRIBUTING.md` |

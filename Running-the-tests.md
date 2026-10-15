![guide, committed](https://img.shields.io/badge/guide-committed-2ea44f) ![verified 2026-10-15](https://img.shields.io/badge/verified-2026--10--15-6e7781) [![bootstrap 94b4127](https://img.shields.io/badge/bootstrap-94b4127-6e7781)](https://github.com/NexusTomorrow/server/commit/94b4127)

Running the test suite on your own machine, and running it in CI on GitHub's runners if you have write access to the repository. Why CI runs only when dispatched is on [Branches and workflow](Branches-and-workflow).

## Before you start

### What you'll have

Every test project's results, either in your terminal or as a `.trx` file from a CI run.

### What you need

- The .NET 10 SDK from the 10.0.4xx band. `global.json` pins `10.0.400` and takes the latest patch in that band.
- For CI runs: write access to [`NexusTomorrow/server`](https://github.com/NexusTomorrow/server) and the [GitHub CLI](https://cli.github.com/), signed in.

### How it works

The tests use xUnit v3 on Microsoft Testing Platform, which `global.json` names as the test runner. That's why `dotnet test` takes the solution through `--solution`, and why options for the test framework itself go after a `--`. Each project under `Tests/` builds to its own test application.

## Run them locally

### The whole suite

From the repository root:

```powershell
dotnet test --solution Source/NexusTomorrow.slnx
```

### One test class

Pass a filter through to the test applications:

```powershell
dotnet test --solution Source/NexusTomorrow.slnx -- --filter-class "*Srp6*"
```

> [!TIP]
> Filter to the class you're working on while you iterate, then run the whole suite once before you commit.

## Run them in CI

### On a pushed branch

1. Dispatch the workflow on the branch, with any filter as `args`:

   ```powershell
   gh workflow run Tests --repo NexusTomorrow/server --ref bootstrap -f args="--filter-class *Srp6*"
   ```

   Leave `args` out to run everything.
2. Find the run it started:

   ```powershell
   gh run list --repo NexusTomorrow/server --workflow Tests --branch bootstrap --limit 1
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

1. Push your current commit as a `wip/` branch:

   ```powershell
   git push origin HEAD:wip/<topic>
   ```

2. Dispatch, watch and download as above, with `--ref wip/<topic>` and `--branch wip/<topic>`.
3. Delete the branch once you have the results:

   ```powershell
   git push origin --delete wip/<topic>
   ```

> [!IMPORTANT]
> Never merge from a `wip/` branch. It's a copy for one test run, and it's gone once the run is.

## Troubleshooting

### The SDK isn't found

`global.json` asks for the 10.0.4xx band. A 10.0.3xx SDK, or any earlier band, doesn't satisfy it. Install the latest 10.0.4xx SDK and run `dotnet --list-sdks` to check it's there.

### The run fails before the test step

The build failed, so there are no test results to download. Open the run's log with `gh run view <run id> --log-failed` and read the build step.

### My pull request shows no checks

The workflow doesn't run on pull requests. A maintainer dispatches it on your branch, or on a copy of it.

## Quick reference

| To | Run |
|---|---|
| **Run everything locally** | `dotnet test --solution Source/NexusTomorrow.slnx` |
| **Run one class locally** | `dotnet test --solution Source/NexusTomorrow.slnx -- --filter-class "*Name*"` |
| **Dispatch CI** | `gh workflow run Tests --repo NexusTomorrow/server --ref <branch>` |
| **Watch a run** | `gh run watch <run id> --repo NexusTomorrow/server` |
| **Get the results** | `gh run download <run id> --repo NexusTomorrow/server --name test-results` |
| **Read a failed build** | `gh run view <run id> --repo NexusTomorrow/server --log-failed` |

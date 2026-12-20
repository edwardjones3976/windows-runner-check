# Windows runner check

This repository verifies two self-hosted Windows runners. The owner starts the workflow manually on `main`. Each job requests one slot for that run and attempt.

Each worker confirms that it is running on Windows, calculates 6 × 7 and writes a small result to its own workspace. A second command process reads it back, checks the slot and run identifiers, and removes the file. A successful job prints a single pass marker.

The workflow requests no token permissions. It uses no project checkout, third-party actions, uploads, caches or hosted fallback. Pull requests are disabled. The workers connect only for a reviewed run and disconnect after one job.

## Reading the result

Open [Actions](https://github.com/edwardjones3976/windows-runner-check/actions/workflows/windows.yml) and choose a run. Check that both jobs passed, each used its own runner and both verification steps completed. An online listener alone does not prove that a job ran.

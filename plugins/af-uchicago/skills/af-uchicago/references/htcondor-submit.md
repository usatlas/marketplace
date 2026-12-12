# HTCondor Submit Rules

Read this reference before writing or submitting an HTCondor submit description
on the UChicago AF, especially one submitted through the `condor_*` tools of the
AF MCP Platform, and when a job sits idle or is held. Jobs that break these
rules can sit idle forever, be refused at submit, or fail on the worker.

## Contents

- [File Transfer and Paths](#file-transfer-and-paths)
- [Logs and Output](#logs-and-output)
- [Resources](#resources)
- [Queues](#queues)
- [After Submitting](#after-submitting)
- [Minimal Template](#minimal-template)

## File Transfer and Paths

Jobs submitted through the MCP `condor_*` tools are submitted remotely by the
`htcondor-api` service, which **spools** the job sandbox on the schedd: the
job's `Iwd` is a spool directory, not the user's `initialdir`. A spooled job can
only reach a worker through file transfer.

- **Always** set both, on every route (MCP or `condor_submit`):

  ```condor
  should_transfer_files   = YES
  when_to_transfer_output = ON_EXIT
  ```

- **Never** set `should_transfer_files = NO`. A spooled job with `NO` can never
  start on a worker — it sits idle or holds. Do not leave it unset either: the
  `IF_NEEDED` default only transfers when the submit host's `FileSystemDomain`
  differs from the worker's, which the submit file does not control.
- Jobs run in a scratch sandbox on the worker, not in the submit directory. Use
  absolute paths for the executable and for every file the job reads from
  `/home`, `/data`, or `/work` (all three are mounted on workers). Do not rely
  on relative paths.
- Never list anything under `/data` or `/work` in `transfer_input_files` or
  `transfer_output_files` — the access point refuses the job at submit. Read
  `/data` and `/work` files directly by absolute path, and write large outputs
  straight to `/data/<user>/...` from the job.

To confirm a job was spooled, query its ad:
`SubmitServiceName == "htcondor-api"` and an `Iwd` under the schedd spool (the
user's directory is in `SUBMIT_Iwd`). Spooled jobs with
`ShouldTransferFiles == "NO"` are the broken case.

## Logs and Output

- Always define `log`, `output`, and `error`, all under `/home/<user>` — never
  on `/data`, `/work`, or `/scratch`. A `log` on `/data` or `/work` is refused
  at submit.
- Put the submit directory (`initialdir`) on `/home`. Submitting from `/data` is
  refused at submit; keep `/work` out of it too.

## Resources

| Rule                   | Detail                                                                                                                                        |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Per-job caps           | `request_cpus <= 16`, `request_memory <= 128GB`; larger requests are refused at submit                                                        |
| Request what is used   | Add some headroom, but jobs that use much more memory than requested are put on hold                                                          |
| Prefer small memory    | `<= 4GB` starts fastest; `>= 8GB` waits much longer because few slots have that much free                                                     |
| No queue-jumping       | Do not set `priority` / `JobPrio`, especially on large-memory jobs — a high-priority job that cannot be placed delays the user's smaller jobs |
| Unset `request_memory` | Defaults to 128 MiB, which most ATLAS jobs exceed — always set it explicitly                                                                  |

## Queues

- Jobs that finish in 4 hours or less: add `+queue = "short"`. Short-queue jobs
  running past 4 hours are held.
- The default (long) queue holds jobs running past 7 days.
- MWT2 overflow is on by default. Add `+ALLOW_MWT2 = False` to keep jobs on the
  AF pool.
- Do not add `requirements` that restrict jobs to non-AF machines unless the
  user asks for it; there may be no such slots available.

## After Submitting

1. **Canary first.** Before submitting many jobs, submit one quick job (a few
   seconds of work) and confirm it completes with `ExitCode 0` and that its
   output files appear where expected.
2. **Report the `ClusterId`.** Do not assume the jobs are running.
3. **Idle for ~10 minutes?** Run the MCP's job-match analysis (or
   `condor_q -analyze <ClusterId>` on a login node) and report why before
   resubmitting anything.
4. **Held?** Read the hold reason (MCP job query, or `condor_q -hold`) before
   resubmitting or releasing. Never resubmit blindly.
5. **Idle or held and `ShouldTransferFiles == "NO"`?** Fix the submit
   description (see [File Transfer and Paths](#file-transfer-and-paths)) and
   resubmit; releasing the job will not help.

## Minimal Template

```condor
executable              = /home/<user>/path/to/run.sh
arguments               = ...
initialdir              = /home/<user>/path/to/workdir
log                     = /home/<user>/path/to/logs/job.$(Cluster).log
output                  = /home/<user>/path/to/logs/job.$(Cluster).$(Process).out
error                   = /home/<user>/path/to/logs/job.$(Cluster).$(Process).err
should_transfer_files   = YES
when_to_transfer_output = ON_EXIT
request_cpus            = 1
request_memory          = 4GB
+queue                  = "short"
queue
```

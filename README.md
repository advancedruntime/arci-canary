# arci-canary

A synthetic CI workload for [status.advancedruntime.com](https://status.advancedruntime.com). Every five minutes, [`canary.yml`](.github/workflows/canary.yml) runs one job on each arci runner label and one on a GitHub-hosted runner, then reports when each job was queued, started and finished. The status page derives Linux VMs and CI Runners from those reports.

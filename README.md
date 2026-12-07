# Corey Jones

Infrastructure Reliability Architect in Birmingham, Alabama. Twelve years in production systems, eight of them in SRE.

I join early and stand up what a company needs to run reliably: observability, Kubernetes, data platforms, and incident response, built from zero and kept in code. Right now I'm the sole SRE at Linq.

**Site and résumé:** [coreyjones.dev](https://coreyjones.dev). It's styled as a status page, with live stats and a few Easter eggs.

## Most of my work is in private repos

Since January 2026 at Linq: 1,200+ merged pull requests across 38 repos. Some of what's in them:

- **Observability.** Self-hosted Grafana, Mimir, Loki, Tempo, and Pyroscope on EKS, all in Terraform, fed by a two-tier OpenTelemetry Collector. Before Linq, at Fetch, I ran Mimir at 22.5M active series.
- **Data platform.** ClickHouse fed by NATS JetStream, with a Parquet archive in S3, run by Argo CD on its own EKS cluster.
- **Platform.** A self-hosted GitHub Actions runner fleet on EKS (ARC and Karpenter) and an AWS Organizations landing zone in OpenTofu.
- **Device management.** A self-hosted Apple MDM with zero-touch enrollment.
- **Incident response.** incident.io as code, paging bots, and status-page tooling.

## Open source

- **[grafana-alert-lint](https://github.com/unorig-username/grafana-alert-lint)** lints Grafana-managed alert rules (Terraform, provisioning YAML, API JSON) for the mistakes that page people at 3am: ratio alerts with no traffic guard, no-data states that page on a broken scrape, rate windows too short for the scrape interval, rules that route nowhere. Ten checks, SARIF and GitHub annotations, and a GitHub Action.
- **[grafana-pr-preview](https://github.com/unorig-username/grafana-pr-preview)** previews a pull request's Grafana dashboards and alert rules in a real Grafana, in a folder of their own, and comments with links. The preview is removed on merge, close, or inactivity, and preview alerts reach only a preview contact point, never the on-call pager.
- **[slo-burn-rate](https://github.com/unorig-username/slo-burn-rate)**, live at **[slo.coreyjones.dev](https://slo.coreyjones.dev)**, turns an SLO into multiwindow, multi-burn-rate alerts: the error budget, how fast each alert fires, and rules for Prometheus, Grafana, and Terraform. It runs in your browser, and its output passes promtool, `terraform validate`, and grafana-alert-lint.
- **[server-challenges](https://github.com/unorig-username/server-challenges)** collects all 23 of my server challenge entries, with results and what mattered for performance.

## Server performance challenges

Everyone implements the same small API, and the maintainer load-tests every entry on the same hardware. I've entered 23 times in 14 languages. The code and the lessons are in [server-challenges](https://github.com/unorig-username/server-challenges).

| Challenge | My best entry | Result |
| --- | --- | --- |
| [Million users](https://github.com/arjaythedev/million-users-challenge/blob/main/LEADERBOARD.md), one 16-core server | C, epoll ([#104](https://github.com/arjaythedev/million-users-challenge/pull/104)) | hit the 1,000,000-user cap |
| [Multicore server](https://github.com/arjaythedev/multicore-server-challenge/blob/main/LEADERBOARD.md) | C, epoll ([#203](https://github.com/arjaythedev/multicore-server-challenge/pull/203)) | 210,000 users |
| [$12 server](https://github.com/arjaythedev/twelve-dollar-server-challenge/blob/main/LEADERBOARD.md), 1 vCPU and 2 GB | C, io_uring ([#290](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/290)) | 280,000 users held for 5 minutes |

For fun, the $12 server also got x86-64 assembly on raw io_uring ([#206](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/206)), COBOL ([#185](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/185)), Lua inside headless Neovim ([#443](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/443)), Emacs Lisp ([#444](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/444)), Prolog ([#455](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/455)), Tcl ([#456](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/456)), TeX ([#457](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/457)), GNU Octave ([#458](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/458)), and Zsh ([#459](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/459)).

Live ranks: [coreyjones.dev/#benchmarks](https://coreyjones.dev/#benchmarks)

## Contact

hello@coreyjones.dev · [LinkedIn](https://www.linkedin.com/in/coreycjones) · [coreyjones.dev](https://coreyjones.dev)

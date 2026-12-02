# This fork

A fork of [router-for-me/Cli-Proxy-API-Management-Center](https://github.com/router-for-me/Cli-Proxy-API-Management-Center),
the management panel of CLIProxyAPI. It exists for one Gateway: a CLIProxyAPI deployment (itself
the fork [ntindle/CLIProxyAPI](https://github.com/ntindle/CLIProxyAPI)) whose
`remote-management.panel-github-repository` points here, so it serves this fork's latest release
as `/management.html`.

## What it changes

| Change | Why | Upstream |
| --- | --- | --- |
| A "Weekly Mythos limit" row on Claude cards (Quota and Auth Files pages) | Anthropic's `/api/oauth/usage` has no Mythos entry, so the panel never showed whether Mythos was still available on a credential. The row reads the window Mythos replies name (for example `7d_oi`) from the server's per-model reply headers (`model_quotas` in the credential list), only for credentials whose model list includes Mythos. The list is cached per connection for an hour; no Mythos request is sent. Fork PR [#1](https://github.com/ntindle/Cli-Proxy-API-Management-Center/pull/1). | [router-for-me#604](https://github.com/router-for-me/Cli-Proxy-API-Management-Center/pull/604), open since 2026-12-02 |

Everything else is upstream's. When upstream ships a change, this fork takes upstream's version and
drops its own.

## Releases

`.github/workflows/fork-release.yml` builds `management.html` and publishes it as the latest
release, tagged `<upstream release>-ntindle.<n>` (for example `v1.29.3-ntindle.1`). Run it by hand
with `gh workflow run fork-release.yml --repo ntindle/Cli-Proxy-API-Management-Center` after a
change lands on `main`; the weekly sync also runs it. The Gateway checks the latest release every
3 hours, and at start, and replaces its copy when the asset's SHA-256 digest differs.

Upstream's own `release.yml` still runs if someone pushes a `v*` tag by hand. Don't: release
through `fork-release.yml`, which runs `bun run verify` first.

## Keeping up with upstream

`.github/workflows/fork-sync-upstream.yml` merges the latest upstream release (a plain `vX.Y.Z`
tag) into `main` every Monday at 09:41 UTC, runs `bun run verify`, pushes, and publishes a release.
The workflows directory always stays as this fork has it (the workflow token cannot push
workflow changes). On a conflict or a failed check nothing is pushed and the run opens or
comments on the issue "Upstream sync needs attention". An agent resolves it: merge by hand, run
`bun run verify`, push `main`, run `fork-release.yml`, close the issue.

Schedules in forks can run late or not at all, so the factory's `factory-upstream-sync.timer`
starts this workflow every Monday as well. Two runs in a day are harmless.

## Going back to upstream's panel

Once upstream ships the Mythos row, set the Gateway's `remote-management.panel-github-repository`
back to `https://github.com/router-for-me/Cli-Proxy-API-Management-Center` (or remove the key; that
URL is the default). The Gateway picks up upstream's latest release within 3 hours.

# dsh-token-gauge · Token Gauge Dashboard

<p align="center">
  <img src="screenshots/single-classical.png" alt="Single gauge · Vintage skin" width="48%">
  <img src="screenshots/dual-starfield.png" alt="Dual gauge · Starfield skin" width="48%">
</p>

<p align="center">
  <img src="screenshots/styles.png" alt="Vintage / Macaron / Minimal / Starfield skins" width="78%">
</p>

<p align="center">
  <a href="https://github.com/liumiaozhi/dsh-token-gauge/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/liumiaozhi/dsh-token-gauge?style=flat-square"></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/github/license/liumiaozhi/dsh-token-gauge?style=flat-square"></a>
  <img alt="DeepSeek Harness" src="https://img.shields.io/badge/DeepSeek%20Harness-Web%20Plugin-4f46e5?style=flat-square">
</p>

A sidebar Token gauge for **DeepSeek Harness (DSH)**. Four skins — Vintage, Macaron, Minimal and Starfield — turn token speed, session/today usage and spend, and cache hit rate into a quick car-dashboard read.

> Preview images use sample data. Real values come from local DSH sessions through the billing plugin; nothing is fabricated.

## Features

- **Two structures**
  - **Single**: token-speed gauge on the left, current-session / today tokens and spend on the right, cache-hit progress bar at the bottom.
  - **Dual**: token-speed gauge and cache-hit gauge side by side on top; current-session and today tokens / spend below.
- **Four skins**: Vintage (warm amber), Macaron, Minimal, Starfield. Structure and skin combine freely — eight presentations.
- **Live speed**: reads streaming output deltas from the current session and moves the needle smoothly across 0–500 tokens/s.
- **Cache gauge**: 70–100% range with 70 / 75 / 100 ticks; below 70% the needle parks at 70% while the readout keeps the real value.
- **Token formatting**: always in **k (thousand tokens)**, two decimals and thousands separators, e.g. `15,098.77k`.
- **Settings**: the slider icon at the card's top-right opens structure/skin choices; selections persist in `localStorage`.
- **Theme-aware** and dependency-free: no billing plugin, no chart library, no external CDN. The Host half aggregates DSH session logs itself.

## Install

The plugin ships its own Host half: it reads DSH's `sessionPersistence` logs and aggregates usage locally. **No billing plugin is required.**

```bash
dsh plugin --profile web add dsh-token-gauge
```

From source (current repository version):

```bash
git clone https://github.com/liumiaozhi/dsh-token-gauge.git
dsh plugin --profile web add "link:<absolute-path-to-repo>"
```

> 1.2.1 requires DSH `>=0.3.0-rc.5 <0.5.0-0`; stay on 1.1.1 for DSH 0.2.x.

Restart or hard-refresh DSH. The card appears at the sidebar footer. On DSH 0.2.x it overrides the shipped billing trigger at the same slot; DSH 0.3 removed that built-in card, so the gauge now shows as its own entry. Neither case needs a billing plugin.

## Usage

1. Click the slider icon at the **top-right** of the card.
2. Choose **Single / Dual** under Layout.
3. Pick one of **Vintage / Macaron / Minimal / Starfield**.
4. Start a conversation; speed follows streaming output and usage refreshes every 1.5s.

<p align="center">
  <img src="screenshots/settings.png" alt="Settings: layout and four skins" width="62%">
</p>

## Data

| Metric | Source |
| --- | --- |
| Token speed | Streaming text / reasoning / tool-call deltas of the current session, estimated over a 0–500 tokens/s scale |
| Current-session tokens | `input + output` over all turns of the current session |
| Today tokens | Today's `input + output` from the plugin's own `byDay` aggregate |
| Current-session spend | Estimated from successful model calls in the current session |
| Today spend | Estimated from DeepSeek Flash / Pro list prices with peak/off-peak bands |
| Cache hit rate | Today's `cacheHit / (cacheHit + cacheMiss)`, gauge range 70–100% |

The Host half reads `assistant/message.usage` from DSH `sessionPersistence`, adds 0.02 CNY per web-search call, and prices DeepSeek Flash (2 / 0.04 / 8 CNY per million tokens) and Pro (9 / 0.3 / 27). Peak hours are weekdays 09–12 and 14–18; weekends and off-peak are half price. Unknown models fall back to Flash rates. Amounts are estimates, not an official invoice.

## Development

```bash
git clone https://github.com/liumiaozhi/dsh-token-gauge.git
cd dsh-token-gauge
dsh plugin --profile web add "link:$PWD"
```

`client.js` is a hand-written Client bundle; no build step. DSH Client HMR reloads it after edits; refresh the page if HMR is unavailable.

The release process (version rules, pre-flight checks, `NPM_TOKEN` setup, rollback and troubleshooting) is documented in [RELEASING.md](RELEASING.md). Pushing a `v*` tag runs `.github/workflows/release.yml`, which publishes to npm and creates the GitHub Release.

## Compatibility

- DSH `>=0.3.0-rc.5 <0.5.0-0` (verified on 0.3.0-rc.5 and 0.4.0-rc.2); use 1.1.1 on 0.2.x.
- DSH Web (`platform: web`), requiring `@deepseek-ai/dsh-client-ui-sidebar` and `@deepseek-ai/dsh-client-ui-session`.
- Host half uses DSH's built-in `sessionPersistence` and `webServer`; no billing plugin.
- Preview images are generated from the actual component styles with sample data.

## Changelog

### 1.2.1

- Support DSH 0.4.0-rc.2: `engines.dsh` and `dsh.compatibility.dsh` are widened to `>=0.3.0-rc.5 <0.5.0-0`. DSH still compares the range as semver with `includePrerelease`; the old `0.4.0-0` ceiling rejected the whole 0.4 line and the bundle was disabled as `incompatible-version`.
- Checked against the 0.4 upgrade guides: `webServer.register`, `sessionPersistence` reads, the `sidebar.footer.action` slot, `sessions.binding().eventSource` and `locale.register` are unchanged. On 0.4.0-rc.2 the usage-stats route returns 200, the `usage-billing` Client slot is active, and the sidebar card with its live speed gauge renders normally.

### 1.2.0

- Support DSH 0.3.0-rc.5: `engines.dsh` is now `>=0.3.0-rc.5 <0.4.0-0`. DSH compares the range as real semver with `includePrerelease`, so the old `<0.3.0-0` ceiling rejected the whole 0.3 line and the plugin was disabled as `incompatible-version`.
- Strip the UTF-8 BOM from `cordis.patch.yml`: DSH 0.3's loader parses YAML 1.2 strictly and rejected the overlay with `Unexpected scalar at node end`.
- Adopt the WebServer route auth introduced in DSH 0.2.2-rc.2: `/api/token-gauge/usage-stats` declares `auth: 'anonymous'` explicitly (the handler still allows loopback requests only), so the card can load its data under 0.3's `required` default.
- Ship `screenshots.json` in the npm package.
- DSH 0.3 no longer has the built-in billing card seat; the gauge now appears as its own sidebar entry.

### 1.1.1

- Fix a startup failure on DSH 0.2.x: the Client bundle now registers under its package name `dsh-token-gauge` instead of `dsh-cost-dashboard`. The loader matches module factories by package name, so the old id left the row unregistered, the bundle was re-requested and executed twice, and the second registration threw `duplicate factory registration` — surfacing as `web boot: 1 entry did not activate` / `dsh-token-gauge: import failed`.
- Declare `engines.dsh` and `dsh.compatibility` for DSH `>=0.2.0-rc.1 <0.3.0-0`, so an incompatible runtime is rejected at install time with a clear message instead of surfacing as a boot failure.

## License

[MIT](LICENSE) © 2026 liumiaozhi

# AI agent telemetry blocklist

[Subscribe to AI agent telemetry DNS rules](https://raw.githubusercontent.com/fun-ed/blahdns/master/hosts/ai-agent-telemetry.txt). Last review: 2026-12-30.

The list contains exact ABP DNS rules (`|hostname|`) for reviewed product telemetry, usage analytics, metrics and crash reporting hosts used by AI coding agents, IDE extensions, desktop applications and CLIs. Each hostname has a public evidence reference. A DNS rule applies to the whole hostname. Blocking telemetry can disable diagnostics, usage reporting or support features, and may cause retries. Application behavior under blocking has not been tested across every client release.

## Included hosts

| Product | Exact DNS host | Evidence and purpose |
|---|---|---|
| Kiro IDE, CLI, Web | `telemetry.us-east-1.kiro.dev` | [Firewall requirements, 2026-11-18](https://kiro.dev/docs/privacy-and-security/firewalls.md), US East telemetry |
| Kiro IDE, CLI, Web | `telemetry.eu-central-1.kiro.dev` | Same official documentation, Europe telemetry |
| Kiro GovCloud | `telemetry.us-gov-east-1.kiro.dev` | Same official documentation, GovCloud telemetry |
| Kiro GovCloud | `telemetry.us-gov-west-1.kiro.dev` | Same official documentation, GovCloud telemetry |
| Kiro CLI and legacy IDE | `prod.us-east-1.telemetry.desktop.kiro.dev` | Same official documentation, IDE 1.4.61 and earlier, CLI telemetry |
| Kiro legacy IDE | `prod.eu-central-1.telemetry.desktop.kiro.dev` | Same official documentation, IDE 1.4.61 and earlier |
| Kiro Web | `prod.us-east-1.telemetry.kiro.aws.dev` | Same official documentation, telemetry and metrics |
| Augment IDE / Auggie CLI | `evs.grdt.augmentcode.com` | [Official network requirements](https://docs.augmentcode.com/setup-augment/network-configuration.md), analytics and telemetry |
| GitHub Copilot client | `copilot-telemetry.githubusercontent.com` | [Official allowlist reference](https://docs.github.com/en/copilot/reference/copilot-allowlist-reference), Copilot client telemetry |
| Copilot Individual CLI / IDE | `telemetry.individual.githubcopilot.com` | [2026 CLI capture, v1.0.24](https://sperixlabs.org/post/2026/04/what-leaves-your-workstation-when-you-use-an-llm-coding-cli/) and [November sandbox observation](https://github.com/steven-zhc/lingtai/issues/1301), Application Insights usage telemetry |
| Cursor IDE | `metrics.cursor.sh` | [Versioned forum observation](https://forum.cursor.com/t/cursor-connects-to-multiple-undocumented-domains/162860), 3.7.21/3.8.22, error/crash reporting and session heartbeat; purpose attributed to the forum response, not an official network specification |
| Crush CLI | `data.charm.land` | [Pinned upstream event transport](https://github.com/charmbracelet/crush/blob/821cc621a1c2eb18338b85b8dccffa68d9a2193c/internal/event/event.go), PostHog usage/error events; [opt-out documentation](https://github.com/charmbracelet/crush/blob/main/docs/advanced/06-metrics.md) |
| Claude Code | `http-intake.logs.us5.datadoghq.com` | [Official network requirements](https://code.claude.com/docs/en/network-config#network-access-requirements), optional operational telemetry; shared Datadog endpoint may affect other clients. |
| Claude Code | `browser-intake-us5-datadoghq.com` | Same official network requirements, optional operational error reporting; shared Datadog endpoint. |
| Cherry Studio | `analytics.cherry-ai.com` | [Upstream analytics configuration](https://github.com/CherryHQ/cherry-studio/blob/main/src/main/services/analytics/config.ts). |
| T3 Code | `ingest.t3.codes` | [Upstream analytics service](https://github.com/pingdotgg/t3code/blob/main/apps/server/src/telemetry/AnalyticsService.ts). |

Datadog's broader service-domain blocking is an operator policy in the general blacklist. This exact-host subscription includes only the two documented Claude Code Datadog destinations; shared logging and error reporting for other applications may also be affected.

## Reviewed products and limitations

The review also checked telemetry behavior for the following tools. Where traffic uses shared infrastructure, inference APIs, feature flags, authentication, downloads, or user-configured OTLP endpoints, a DNS rule cannot selectively deny the telemetry request. The following review records the scope and relevant upstream documentation so users can use product settings or their own application-specific egress policy.

| Product | Evidence / disposition |
|---|---|
| Claude Code, Claude Desktop, Cowork | [Desktop firewall](https://claude.com/docs/third-party/claude-desktop/firewall.md), [Code data usage](https://code.claude.com/docs/en/data-usage), [CLI capture](https://sperixlabs.org/post/2026/04/what-leaves-your-workstation-when-you-use-an-llm-coding-cli/). Code telemetry can share `api.anthropic.com`; Datadog intake is shared; `statsig.anthropic.com` may also serve feature flags. |
| OpenAI Codex CLI/Desktop, ChatGPT desktop | [Codex OTEL configuration](https://github.com/openai/codex/blob/main/codex-rs/otel/README.md), [network guidance](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps), [CLI capture](https://sperixlabs.org/post/2026/04/what-leaves-your-workstation-when-you-use-an-llm-coding-cli/). Observed `ab.chatgpt.com` also serves feature configuration. Sentry org endpoints and configurable OTLP destinations are not established as exclusive agent telemetry hosts. |
| Gemini CLI, Antigravity | [Gemini Clearcut source](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/telemetry/clearcut-logger/clearcut-logger.ts), [Gemini telemetry docs](https://geminicli.com/docs/cli/telemetry/), [Antigravity CLI research](https://github.com/bon3head/agent-cli-internals/blob/main/findings/antigravity/05-telemetry.md). `play.googleapis.com` is shared Google infrastructure. Configured OTLP exporters are independent. |
| Cline, Roo Code, Kilo Code, Continue | [Cline telemetry controls](https://docs.cline.bot/enterprise-solutions/monitoring/telemetry), [Roo privacy](https://github.com/RooCodeInc/Roo-Code/blob/main/PRIVACY.md), [Kilo telemetry](https://kilo.ai/docs/getting-started/settings/product-telemetry), [Continue historical issue](https://github.com/continuedev/continue/issues/2082). Shared PostHog and product-specific `data.cline.bot` with possible feature configuration are held. |
| OpenCode, Aider, Goose, OpenHands | [OpenCode issue](https://github.com/anomalyco/opencode/issues/5554), [Aider analytics source](https://github.com/Aider-AI/aider/blob/main/aider/analytics.py), [Goose usage data](https://block.github.io/goose/docs/guides/usage-data), [OpenHands historical Canvas issue](https://github.com/OpenHands/OpenHands/issues/17898) and [current defaults](https://github.com/OpenHands/OpenHands/blob/main/config/defaults.json). Shared PostHog or version-specific evidence; use supported opt-outs. |
| Cursor CLI | [2026 CLI capture](https://sperixlabs.org/post/2026/04/what-leaves-your-workstation-when-you-use-an-llm-coding-cli/) shows traces on `api2.cursor.sh`, which is also a service API. Only documented/observed separate metrics host is included. |
| Windsurf, Zed, JetBrains AI/Junie, Replit, Sourcegraph/Cody | [Windsurf analytics API](https://docs.windsurf.com/ro/windsurf/accounts/api-reference/user-page-analytics), [Zed telemetry](https://zed.dev/docs/telemetry), [JetBrains AI activity](https://www.jetbrains.com/help/air/ai-activity-and-impact.html), [Replit analytics](https://docs.replit.com/features/publishing/project-analytics), [Cody architecture](https://sourcegraph.com/github.com/sourcegraph/cody/-/blob/ARCHITECTURE.md). No current exclusive dedicated exact host was established. |
| Trae, Amazon Q Developer | [Trae versioned capture](https://github.com/segmentationf4u1t/trae_telemetry_research), [Q firewall requirements](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/firewall.html). Observed ByteDance collection and AWS client telemetry hosts may serve other products. |
| Qwen Code, CodeBuddy, Qoder, Pi, Oh My Pi, Magpie | [Qwen telemetry](https://github.com/QwenLM/qwen-code/blob/main/docs/developers/development/telemetry.md), [CodeBuddy monitoring](https://www.codebuddy.ai/docs/cli/monitoring), [Qoder data access](https://docs.qoder.com/cloud-agents/api/conventions/data-and-access), [Oh My Pi exporter](https://github.com/can1357/oh-my-pi/blob/main/packages/coding-agent/src/telemetry-export.ts). Configurable exporters or insufficient evidence of a dedicated remote host. |
| Hermes Agent, OpenClaw, Amp, Devin CLI, SWE-agent, DeepSeek-related third-party CLI projects | [Hermes FAQ](https://hermes-agent.nousresearch.com/docs/reference/faq), [Devin CLI controls](https://docs.devin.ai/cli/enterprise/controls). No current dedicated exact default telemetry FQDN established in this review. |

A shared OTLP, PostHog, Datadog, Sentry or Statsig collector can carry data from unrelated applications. Product-specific evidence and current versions are required before expanding the list. Operator-configured observability endpoints can be disabled in the relevant agent configuration. Please include the exact hostname, client version, evidence URL, observed purpose and impact when proposing additions.

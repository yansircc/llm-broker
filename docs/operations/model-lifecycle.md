# Model catalog lifecycle

For model support audits and updates, use the project
[`model-align` Skill](../../.agents/skills/model-align/SKILL.md).

Provider model availability and retirement rules live in `internal/driver`.
Catalog visibility and request validation use the same model entry; the relay
never substitutes the suggested replacement. Pricing entries remain available
for historical usage after selection is retired.

## Codex model catalog and retirement

The relay lists the Codex models maintained in `internal/driver/codex_models.go`.
It does not fetch an upstream model catalog. Successful requests can change the
model used for subsequent quota probes. The cold-start probe uses `gpt-6.2-sol`.

OpenAI began rolling out `gpt-6.3-astra` to Codex on December 11, 2026. The
relay lists an 872,000-token maximum configurable Codex context for GPT-6.3
Astra and GPT-6.2 Sol. Their Codex defaults are 272,000 and 500,000 tokens,
respectively. The public OpenAI API documents a 1,050,000-token window for
these models. GPT-6.3 Astra shares GPT-6.2 Astra's Standard pricing, including
the higher rates above 272,000 input tokens. Access during rollout depends on
the selected account or workspace.
[Codex models](https://learn.chatgpt.com/docs/models)
· [GPT-6.3 Astra API model](https://developers.openai.com/api/docs/models/gpt-6.3-astra)

OpenAI removed GPT-5.6 Sol and Terra from most Codex pickers on December 2
and announced affected thread migration starting December 23. Production
request logs show both models still completed requests after December 2.
They remain selectable pending verification of upstream support on the relay.
Existing retirement hints that pointed to GPT-5.6 Sol or Terra now point to
GPT-6.2 Sol or GPT-6.1 Terra, respectively.
[Codex retirement notice](https://learn.chatgpt.com/docs/models#gpt-56-sol-and-terra-retirement)

## Codex: verified 2026-11-28

Minimal requests through the production ChatGPT-authenticated relay returned
HTTP 400 with `The '<model>' model is not supported when using Codex with a
ChatGPT account.` for all of these selections:

- `gpt-5.2-codex`
- `gpt-5.1-codex`, `gpt-5.1-codex-max`, `gpt-5.1-codex-mini`
- `gpt-5-codex`, `gpt-5-codex-mini`, `codex-1`
- `gpt-5.1`, `gpt-5`

They are omitted from the catalog and rejected locally before scheduling,
request construction, or probing. Date-suffixed variants follow the existing
canonical model lookup. These findings apply to this relay's ChatGPT accounts;
the API's independent lifecycle is not used as proof of subscription access.

In the same preflight, both `gpt-6.2-astra` and `gpt-6.2-sol` returned HTTP 200
and `response.completed`. They remain supported. This does not establish access
for every ChatGPT account, or resolve the separately reported Astra rejection.
No account entitlement cache or model fallback is introduced by this release.

## Claude Opus and Sonnet 5.6 (2026-12-22)

`claude-opus-5-6` and `claude-sonnet-5-6` use their public IDs upstream.
Both have a native 1M context window and a 128K output limit. Standard
input, output, cache read and five-minute write prices match their respective
5.5 models. The relay estimates standard rates even for fast mode.

Use Claude Code 2.1.354 or later. Access depends on the account and
organization policy, including data retention requirements for Opus 5.6.
The relay keeps Opus 5.5 as the suggested replacement for Opus 4.5.

Native clients should omit thinking or use adaptive thinking, omit sampling
parameters, avoid forced tool calls and preserve earlier turns when returning
thinking blocks. The compatible API also accepts `claude-opus-5.6` and
`claude-sonnet-5.6` and sends adaptive thinking with medium effort.

[Claude Code](https://code.claude.com/docs/en/model-config)
· [Model specifications](https://platform.claude.com/docs/en/about-claude/models/overview)
· [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
· [Opus migration](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)
· [Sonnet migration](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)

## Claude: scheduled retirement

| Model | Local retirement boundary | Suggested replacement |
| --- | --- | --- |
| `claude-sonnet-4-5` | 2026-11-30 00:00:00 UTC | `claude-sonnet-5-6` |
| `claude-opus-4-5` | 2027-01-22 00:00:00 UTC | `claude-opus-5-5` |

Anthropic publishes retirement dates without an exact time on its lifecycle
page. This relay interprets those dates as the start of that UTC day; the table
is a local cutoff policy, not a claim about the provider's precise switch time.
Before that boundary, the models remain listed and callable. At and after the
boundary, both model-list surfaces omit them and native, compatible, build and
probe boundaries reject them with HTTP 400 and a replacement hint. No timer,
database migration, background task, or service restart is needed. Requests
already accepted upstream are not cancelled by this policy.

`claude-opus-4-7` advertises its native 1,000,000-token context window. Opus 4.6
and Sonnet 4.6 retain their 200,000-token default; optional 1M access depends on
the request variant and plan.

## Failure model and verification

Known unsupported selections must not consume account retries or mutate account
availability. Rejections use the existing structured driver log and error path;
logs are diagnostic evidence, not eligibility state. Clock decisions use UTC
instants from the model entry. Deadline tests cover one nanosecond before, at,
and after each boundary, including compatibility aliases and historical costs.
Protocol tests use active models so future retirement cannot bypass the behavior
being tested.

```sh
go test ./...
go test -race ./...
go vet ./...
```

Production verification checks authenticated native and compatible catalogs,
local rejection of retired models, real current-model inference, one active
traffic writer, and deployed binary identity against the release commit.

Sources checked on 2026-11-28:

- https://learn.chatgpt.com/docs/models
- https://developers.openai.com/api/docs/deprecations
- https://platform.claude.com/docs/en/about-claude/model-deprecations
- https://code.claude.com/docs/en/model-config
- https://github.com/openai/codex/issues/63055 (user report, not a confirmed root cause)

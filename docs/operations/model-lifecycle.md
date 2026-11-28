# Model catalog lifecycle

For model support audits and updates, use the project
[`model-align` Skill](../../.agents/skills/model-align/SKILL.md).

Provider model availability and retirement rules live in `internal/driver`.
Catalog visibility and request validation use the same model entry; the relay
never substitutes the suggested replacement. Pricing entries remain available
for historical usage after selection is retired.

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

## Claude: scheduled retirement

| Model | Local retirement boundary | Suggested replacement |
| --- | --- | --- |
| `claude-sonnet-4-5` | 2026-11-30 00:00:00 UTC | `claude-sonnet-5-5` |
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

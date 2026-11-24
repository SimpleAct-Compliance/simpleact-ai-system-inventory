# AI inventory

**What is not in the register does not get classified, documented or monitored.** The inventory is the first step and the one that takes longest, not because of the fields but because of the search.

[Deutsche Fassung](README.md)

---

## The actual problem

The smaller share of AI in a company was bought as an AI project. The larger share sits inside purchased software, hangs off an interface, or is a feature a vendor added in the last release.

An email asking "which AI tools do you use?" returns the known cases. That is not an inventory but a list of what people remember.

## Five sources, and what only each one finds

| Source | Finds | Misses |
|---|---|---|
| **Procurement and supplier list** | purchased tools with a contract | free services, individual subscriptions |
| **Expense claims** | individual subscriptions that bypass procurement | services without an invoice |
| **Single sign-on (SSO)** | whatever runs through central login | services with their own login |
| **Network logs, aggregated** | services without contract or login | use on private devices |
| **Release notes of existing software** | AI features added later | nothing, but only if someone reads them |

The right-hand column is why one source is never enough. The last row is the most common case: a CRM gets a summary feature, an applicant tool gets pre-sorting. There is no project, no purchase, no request, and from that release on an AI system processes personal data.

**What counts in an audit is not the claim of completeness but the evidence of the search.** Record which sources, when, and with what result. See (German): [finding what nobody reported](./knowledge-base/eu-ai-act/provider-and-model-registers.md).

## One entry per purpose

Not per tool. A language model running in three departments for three purposes needs three entries: the classification, the people affected and the oversight differ.

The temptation to do it differently is strong, since one entry is less work. The cost comes later: a classification across three purposes has to follow the riskiest one, and then obligations apply to all three that only one of them needs.

## The three fields most often missing

| Field | Why it is missing | What does not work without it |
|---|---|---|
| **Model and version** | nobody asks the vendor | a silent model change cannot be detected |
| **Who checks the output, and how fast** | "oversight: yes" feels like an answer | Art. 14 cannot be evidenced |
| **Does the output touch an Annex III area** | sounds like law, not like inventory | the role change under Art. 25 goes unnoticed |

All three are in the [field list](./knowledge-base/eu-ai-act/inventory-fields.md) (German) with reasoning.

## Contents (German)

| Document | Content |
|---|---|
| [Why the inventory comes first](./knowledge-base/eu-ai-act/overview.md) | order, dates, what the postponement does not postpone |
| [What counts as a system](./knowledge-base/eu-ai-act/definitions.md) | when something needs an entry and when not |
| [Whose system is it](./knowledge-base/eu-ai-act/scope-and-actors.md) | provider, deployer, and the unnoticed role change |
| [What classification needs from the inventory](./knowledge-base/eu-ai-act/risk-logic.md) | which fields feed the classification |
| [The fields](./knowledge-base/eu-ai-act/inventory-fields.md) | each field with reasoning and a typical mistake |
| [Finding vendors and models](./knowledge-base/eu-ai-act/provider-and-model-registers.md) | the search, embedded AI, aggregated network logs |
| [Register and ownership](./knowledge-base/eu-ai-act/inventory-and-governance.md) | who maintains, who reviews, how to notice decay |

### Templates (German)

| Template | Purpose |
|---|---|
| [Inventory entry](./templates/ai-system-inventory-template.md) | one entry per system and purpose |
| [Field dictionary](./templates/inventory-field-dictionary.md) | what goes into each field, to hand out |
| [Example register](./templates/example-ai-system-register.md) | six filled-in entries, including uncomfortable ones |
| [Ownership model](./templates/ownership-model.md) | three roles per entry, with boundaries |
| [Review workflow](./templates/review-workflow.md) | how an entry stays current |

Machine-readable: [framework/simpleact-framework.json](./framework/simpleact-framework.json), [llms.txt](./llms.txt). Free Excel template in English: [AI inventory template](https://simpleact.eu/ai-inventory-template).

## Before and after

- in parallel: [vendor register](https://github.com/SimpleAct-Compliance/simpleact-model-vendor-register), who supplies the model and with what commitments
- after: [risk classification](https://github.com/SimpleAct-Compliance/simpleact-ai-risk-classification-eu), which class per purpose
- across: [governance framework](https://github.com/SimpleAct-Compliance/simpleact-ai-governance-framework)
- integration: [integrations](https://github.com/SimpleAct-Compliance/simpleact-integrations-apis), so registers fill themselves instead of being maintained by hand

## In software

[SimpleAct](https://simpleact.eu) keeps the AI register linked to classification, records of processing and vendor management: **[AI register](https://simpleact.eu/ki-register)**

## Status and licence

Last updated: 2026-11-24. MIT licence, free to use, also commercially. Not legal advice.

# AI usage policy

Which AI tools may be used, with what data, and how their work is recorded.

## 1. Approved tools and providers

- The process owner and security lead keep a list of approved AI tools, models and providers, with the data class each may receive.
- Use only accounts the organisation controls (business or enterprise plans with no training on our data, and a data-processing agreement).
- Personal accounts and unapproved tools must not be used for organisation code or documents.

## 2. Data classes

| Class | Examples | May go to an approved AI provider |
|---|---|---|
| Public | Open-source code, published docs | Yes |
| Internal | Source code, specifications, designs | Yes, approved providers only |
| Confidential | Unreleased plans, pricing, contracts, security findings | Only if the provider is approved for confidential data |
| Restricted | Secrets, credentials, keys, customer data, personal data, production logs with personal data | Never |

Data residency rules of a customer or region (for example India or the EU) apply to AI providers like any other processor.

## 3. Permissions per agent

| Permission | Allowed |
|---|---|
| Read the repository and the documents its brief names | Yes |
| Write to allowed paths on its own branch | Yes |
| Run builds and tests locally or in a sandbox | Yes |
| Open a PR | When the brief grants it |
| Merge | Only the merge agent, after human approval ([source-control-and-release.md](source-control-and-release.md) §2.3) |
| Deploy, change repository settings | Never |
| Access production systems or data | Never |
| Install tools or packages globally on a shared host | Only with a brief that says so |
| Open network access | Limited to package registries and approved hosts |

Run agents in a sandbox, container or dedicated machine where possible.

## 4. Model diversity

- **Model family** means models from the same provider and the same model line (for example, all versions and sizes of one provider's flagship series). Two sizes or versions from the same line are the same family. The approved-tools list (§1) names the family of each approved model.
- Critical changes ([review-and-verification.md](review-and-verification.md) §2.1) are verified by a different model family from the one that wrote them (Full: must; Lite: should).
- **Full projects must have at least two approved model families**, from different providers, available to every repository.
- **Fallback.** If a second family is unavailable (outage, data-residency limit, contract), the critical change waits, or a human who did not write the brief reviews the whole critical diff line by line and records this on the PR. The fallback is never silent.
- Record which family wrote and which verified in the provenance ledger.
- Keep the process runnable with either approved provider for every role.

## 5. Human accountability

- The person who merges a change, or approves it for the merge agent, is accountable for it, whoever wrote it.
- "The AI wrote it" is never a reason in an incident review. The question is which control should have caught it.

## 6. Attribution

- **No AI attribution** anywhere in the repository: no `Co-Authored-By` trailer naming an AI, no "generated with" text, and no AI tool or model names in commit messages, PR titles or descriptions, code comments or documents.
- The commit author is the accountable human or the configured owner identity.
- AI involvement is recorded only in the provenance ledger ([security-and-provenance.md](security-and-provenance.md) §5), which is kept outside commit history (Full: must; Lite: should).
- Agent tools that add attribution by default must be configured to turn it off. The verifier fails a PR that contains it.

## 7. Customer-facing AI disclosure

If a contract, regulation or the customer requires disclosure of AI use in development, the product owner records it as a requirement and the release notes state it.

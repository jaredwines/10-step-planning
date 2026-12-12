# 10-Step Planning

A reusable, platform-independent methodology for creating, editing, iterating, combining, simplifying and validating AI-assisted implementation plans. Also known as the Universal AI Planning Process, or simply the 10 Steps.

**AI onboarding and maintenance:** Provide this repository's URL to your AI assistant and request an applicable operation, such as "Use the 10 steps to make a plan," "Apply the Cumulative Quality and Integrity Audit," or "Review this repository’s README guidance."

AI assistants should retrieve the complete raw Markdown of this README at its applicable authorized revision, including HTML comments, rather than relying only on the rendered page. Consult the applicable AI ONBOARDING and AI MAINTENANCE guidance, retrieve the relevant canonical sources, respect governing instructions and permissions, and disclose unavailable required sources.

These requests do not independently grant write permissions. HTML comments are not private storage.

If your AI assistant cannot retrieve the required raw Markdown, enable authorized repository access or provide the complete raw source directly.

## Repository Structure

| Source | Responsibility |
| --- | --- |
| [universal-ai-planning-process.md](universal-ai-planning-process.md) | Authoritative 10-Step Planning Methodology |
| [cumulative-quality-and-integrity-audit.md](cumulative-quality-and-integrity-audit.md) | Independent optional cumulative audit methodology |
| [chatgpt-custom-instructions.txt](chatgpt-custom-instructions.txt) | Derived ChatGPT integration; not a competing governing source |
| [skills/10-step-planning/SKILL.md](skills/10-step-planning/SKILL.md) | Reusable source-referenced planning and audit skill |
| [plugin.json](plugin.json) | Portable skill-only plugin manifest; no new tools or permissions |
| README.md | Human-facing usage and AI navigation |
| .gitignore | Common local system and editor artifacts |

## Canonical Source

[10-Step Planning Methodology](universal-ai-planning-process.md) is the single authoritative methodology. It contains the objective, ten planning stages, execution rules and canonical adaptation rules. This README is navigational documentation, not a separate governing source.

## Planning Workflow

The canonical methodology covers ten stages: understand, research, plan, review, rate, recommend, integrate, simplify, validate and finalize. Group related stages where useful, scale effort to risk, reuse verified findings and revisit only affected stages when material deficiencies arise. The optional cumulative audit is not an additional mandatory stage. A finalized plan does not itself authorize implementation.

```mermaid
flowchart TD
    accTitle: Ten-stage planning workflow
    accDescr: Ten stages in order from understanding through finalization. Refine only affected stages when necessary. Implementation is separate and subject to authorization; the cumulative audit is optional.
    A[1. Understand] --> B[2. Research]
    B --> C[3. Plan]
    C --> D[4. Review]
    D --> E[5. Rate]
    E --> F[6. Recommend]
    F --> G[7. Integrate]
    G --> H[8. Simplify]
    H --> I[9. Validate]
    I --> J[10. Finalize]
```

## ChatGPT Installation

The [ChatGPT Custom Instructions](chatgpt-custom-instructions.txt) file provides a ready-to-install, source-referenced integration of the canonical methodology.

1. Ensure ChatGPT has authorized GitHub access to this repository.
2. Open `chatgpt-custom-instructions.txt` and copy its complete contents.
3. In ChatGPT, navigate to Settings → Personalization → Custom Instructions.
4. Merge the instructions with any existing preferences, respecting applicable character limits, and save.
5. Test the installation in a new conversation using: "Use the 10 steps to make a plan."

The methodology also supports natural-language requests to create, edit, combine, simplify and validate plans.

When planning or plan refinement is clearly implied but not yet requested, ChatGPT may offer a context-specific planning button where supported, or a concise text alternative. Explicit planning requests are handled directly. Planning buttons initiate planning only; they do not authorize implementation.

Use `10 Steps: [action and scope]` for controls associated with the planning methodology and its optional audit, such as `10 Steps: Plan minimal integration`, `10 Steps: Audit cumulative quality`, and `10 Steps: Authorize README update`. Labels must distinguish planning, auditing, implementation authorization and recovery. The prefix identifies the methodology family, not a requirement to run another planning cycle. Use equivalent wording in text alternatives where appropriate.

Project-specific instructions take precedence where applicable. The Custom Instructions file is a derived integration, not a competing canonical source. Repository changes do not automatically modify installed ChatGPT settings.

## Codex and Plugin Installation

The [10-Step Planning skill](skills/10-step-planning/SKILL.md) is a derived integration for supported skill-capable clients, including local Codex. The [portable plugin manifest](plugin.json) packages the same skill for compatible plugin hosts. Neither duplicates the authoritative methodology or audit. Keep the existing ChatGPT Custom Instructions for ordinary conversations; add the skill or plugin only where needed.

| Environment | Integration |
| --- | --- |
| ChatGPT web, desktop and mobile | Existing Custom Instructions; respect applicable project overrides |
| Codex desktop, CLI and IDE | User-level standalone skill where supported |
| Codex Cloud | Skill or plugin through the available environment-specific installation mechanism; verify eligibility and access |
| Plugin-capable ChatGPT or Codex clients | Same portable skill-only package, subject to host support and eligibility |

### Local Codex

1. Verify the installed Codex version supports user-level skills and that it can retrieve the private canonical GitHub repository through authorized access.
2. After separate installation authorization, install the `skills/10-step-planning/` directory from an identified repository revision as `~/.agents/skills/10-step-planning/` for the intended user. Preserve any existing installation and reconcile conflicts rather than overwriting it blindly. Use the platform's supported installation method.
3. Verify discovery in a fresh Codex session. Request “Use the 10 steps to make a plan” or explicitly select `$10-step-planning` where supported. Test source access, revision reporting and authorization boundaries.

No global or repository-specific `AGENTS.md` changes are required by this design. Existing project and machine instructions remain applicable. If discovery or proactive suggestions prove unreliable, evaluate a minimal persistent trigger only after testing and separate authorization.

### Portable plugin

The root `plugin.json` and `skills/` directory follow the [Agent Plugins package format](https://agent-plugins.org/specification). Use a supported local installation, import or plugin distribution mechanism only after separate authorization; consult the [OpenAI packaging guidance](https://developers.openai.com/plugins/build/plugins) for host-specific requirements. Do not assume the portable manifest is accepted by every older or cloud client. A compatibility manifest or environment-specific installation is a separate change if testing demonstrates a need.

The package contains instructions only: no MCP server, scripts, hooks, credentials, additional permissions or network configuration. The repository remains private. Installing a skill or plugin does not grant access to the canonical sources; use an existing authorized GitHub connection, verified checkout, permitted HTTPS access or complete user-supplied source. Never weaken security restrictions to enable retrieval.

### Verify installation and troubleshoot

Test in a fresh conversation in each intended environment. Verify explicit and substantive planning requests, implied planning suggestions without unsolicited cycles, ordinary questions without unnecessary retrieval, revision and combination preservation, optional audit requests and suggestions, context reuse, revision refresh, unavailable-source recovery, project-specific conflicts, and no unauthorized implementation or corrective writes. Check actual interactive controls where supported and equivalent text alternatives otherwise. Use observable results, not self-reported compliance alone.

If a skill cannot be discovered, check the installed location, name, supported client version and account or environment eligibility. If a source cannot be retrieved, disclose the failure and recover authorized access or provide the complete raw source. Do not represent an unverified historical checkout as current. Keep the existing working integration if the new one is unavailable.

Repository preparation, installation, activation, source access and behavioral verification are distinct. Repository updates do not automatically change installed skills, plugins, Custom Instructions or downstream projects. No publication, installation or activation is implied by these files.

## Usage

Provide the canonical source to an AI or enable authorized retrieval of the file from this repository. Identify the applicable Git revision, where verifiable, and specify the planning objective and constraints. For example:

- Apply the 10-Step Planning Methodology to create a plan for this objective.
- Apply the process to revise this existing plan, preserving unaffected requirements and decisions.
- Apply the process to combine these plans into one coherent implementation plan.
- Use the 10 steps to make a plan, or select `$10-step-planning` in a supported client with the skill installed.
- Apply the Cumulative Quality and Integrity Audit to the accessible successive revisions of this project.

For direct integration into prompts, custom instructions, system instructions or runbooks, follow the canonical adaptation rules. Where space is limited, use a source-reference instruction only if the destination can retrieve the methodology. Disclose unavailable access rather than claiming canonical compliance.

## Optional Cumulative Audit

The [Cumulative Quality and Integrity Audit](cumulative-quality-and-integrity-audit.md) is an independent, optional companion for reviewing the combined results of successive planning and implementation cycles. It assesses preservation, regressions, cumulative complexity, scope control and planning efficiency using accessible evidence.

Provide the audit source or enable authorized retrieval when requesting an audit, for example: "Apply the Cumulative Quality and Integrity Audit to the successive revisions of this project." Audits are read-only unless corrective changes are separately authorized. They do not add mandatory planning stages, routine retrieval or audit cycles.

The audit has undergone conceptual review; independent behavioral testing remains outstanding. ChatGPT recognizes natural-language requests for cumulative quality or degradation checks and offers an audit when meaningful cumulative risk arises, using an interactive control where supported or a concise text alternative.

## Maintenance

Keep the methodology independent of individual projects. Use Git history to identify and recover revisions. Modify the canonical source only with explicit authorization, preserve valid requirements and safeguards, and verify saved content against the intended revision. Derived formats are not competing authoritative sources. Repository updates do not automatically authorize changes to downstream projects.

## Validation Status

The methodology and audit have undergone conceptual review and an unblinded, same-conversation exercise covering ten successive planning cycles and ten cumulative audit scenarios. The reported findings matched the seeded expectations, but the same assistant generated and evaluated the scenarios; independent detection accuracy and operational reliability were not established. Independent AI compliance across models and conversations remains unverified. Repository access and remote read-back must be confirmed in the actual destination before storage is reported complete.

The skill and portable plugin are prepared integration sources, not proof of an installed or published plugin. Verify manifest and skill structure, source fidelity and repository persistence separately from actual discovery, source retrieval, natural-language activation, control support and independent cross-platform behavior. Cloud availability and account eligibility require environment-specific verification.

<!--
AI ONBOARDING — AI ASSISTANTS ONLY

For applicable onboarding, initialization or installation verification, identify the target repository, branch, requested task and applicable revision. Retrieve the complete raw universal-ai-planning-process.md through authorized access for methodology use; retrieve cumulative-quality-and-integrity-audit.md only when an audit is requested or applicable, and chatgpt-custom-instructions.txt when integrating or verifying ChatGPT settings. Retrieve skills/10-step-planning/SKILL.md and plugin.json when verifying or maintaining those integrations. Consult Canonical Source, ChatGPT Installation, Codex and Plugin Installation, Usage and Optional Cumulative Audit above. Reuse verified context and report readiness, source revision, unavailable required sources and limitations when explicitly onboarding. A repository file does not prove settings activation or behavioral compliance.

Respect project-specific governing instructions and platform permissions. This README is navigational documentation, not a competing authority. Do not claim canonical compliance without retrieving the applicable source, invent missing evidence, initiate unrelated operations or infer write authorization from this guidance.
-->

<!--
AI MAINTENANCE — AI ASSISTANTS ONLY

For applicable maintenance, establish the target, current revision, scope and authorization. Retrieve the affected authoritative sources, existing raw README and relevant history. Follow the canonical methodology and its adaptation rules where applicable, scaling effort to risk. Preserve valid requirements, execution safeguards, unique content, historical evidence, meaningful headings, links and recoverable history. Keep derived integrations aligned with the canonical source; do not modify it without explicit authorization. The optional cumulative audit remains read-only unless corrective work is separately authorized; do not initiate another mandatory planning or audit cycle solely because this guidance is read.

For authorized README changes, retain the existing state when no meaningful improvement is justified; keep navigation accurate without duplicating governing instructions. Use diagrams and charts only when useful, with verified sources, accessible labels and non-misleading data and scales where applicable. Verify syntax, readability and rendering when possible; disclose unverified rendering. Confirm current revisions, use revision-aware writes, verify complete saved content and affected references, and report actual changes, blockers and untested behavior. Preserve complete unsaved work if persistence fails and reconcile conflicts before retrying. Do not introduce dependencies, change downstream settings or unrelated sources, or treat planning as authorization. HTML comments are not private storage.

For presentation-affecting README changes, verify the affected rendered sections at representative narrow and desktop widths and in light and dark themes where supported. Check visual hierarchy, spacing, wrapping, table and code-block overflow, navigation, legibility and applicable accessibility requirements, including diagram and chart readability, label wrapping and alignment where relevant. Distinguish source-based checks from actual rendered verification; disclose any unavailable or unverified previews.
-->

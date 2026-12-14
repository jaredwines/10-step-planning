# Optimon

A reusable, platform-independent methodology for creating, editing, iterating, combining, simplifying and validating AI-assisted implementation plans.

<p align="center"><a href="mascot/README.md"><img src="mascot/branding/optimon-mascot.png" alt="Optimon, the indigo and ivory digital beast mascot" width="160"></a></p>

**AI onboarding and maintenance:** Provide this repository's URL to your AI assistant and request an applicable operation, such as "Use Optimon to make a plan," "Apply the Cumulative Quality and Integrity Audit," or "Review this repository’s README guidance."

AI assistants should retrieve the complete raw Markdown of this README at its applicable authorized revision, including HTML comments, rather than relying only on the rendered page. Consult the applicable AI ONBOARDING and AI MAINTENANCE guidance, retrieve the relevant canonical sources, respect governing instructions and permissions, and disclose unavailable required sources.

These requests do not independently grant write permissions. HTML comments are not private storage.

If your AI assistant cannot retrieve the required raw Markdown, enable authorized repository access or provide the complete raw source directly.

## Contents

- [Repository Structure](#repository-structure)
- [Mascot](#mascot)
- [Canonical Source](#canonical-source)
- [Planning Workflow](#planning-workflow)
- [Installation](#installation) — [ChatGPT](#chatgpt-installation), [Codex](#codex-installation), [Verification](#installation-verification), [Troubleshooting and Rollback](#troubleshooting-and-rollback)
- [Usage](#usage)
- [Optional Cumulative Audit](#optional-cumulative-audit)
- [Maintenance](#maintenance)
- [Validation Status](#validation-status)

## Repository Structure

| Source | Responsibility |
| --- | --- |
| [universal-ai-planning-process.md](universal-ai-planning-process.md) | Authoritative Optimon Planning Methodology |
| [cumulative-quality-and-integrity-audit.md](cumulative-quality-and-integrity-audit.md) | Independent optional cumulative audit methodology |
| [chatgpt-custom-instructions.txt](chatgpt-custom-instructions.txt) | Derived ChatGPT integration; not a competing governing source |
| [skills/optimon/SKILL.md](skills/optimon/SKILL.md) | Reusable source-referenced planning and audit skill |
| README.md | Human-facing usage and AI navigation |
| [mascot/](mascot/README.md) | Optimon mascot artwork, character guide and collection overview |
| .gitignore | Common local system and editor artifacts |

## Mascot

Optimon is an original, unofficial fan-made Digimon character and the visual mascot of the Optimon Planning Methodology. Explore the [character and asset guide](mascot/README.md) or view the [collection overview](mascot/overview.png).

## Canonical Source

[Optimon Planning Methodology](universal-ai-planning-process.md) is the single authoritative methodology. It contains the objective, ten planning stages, execution rules and canonical adaptation rules. This README is navigational documentation, not a separate governing source.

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

## Installation

Choose the integration for your client. ChatGPT uses account-level Custom Instructions; Codex uses a standalone user-level skill installed separately in each local execution environment. Both retrieve the same authoritative sources.

### ChatGPT Installation

Install once per ChatGPT account. Custom Instructions apply across supported web, macOS, Windows, iOS and Android clients signed into that account.

1. Ensure ChatGPT has authorized GitHub access to this public repository.
2. Copy the complete contents of [chatgpt-custom-instructions.txt](chatgpt-custom-instructions.txt).
3. For manual installation, the user opens Settings → Personalization → Custom Instructions and selects the ChatGPT instructions if separate instruction fields are shown. Use an authorized non-browser settings capability only where supported; otherwise provide a manual handoff. Do not use in-app browser control, Computer Use or browser automation for Optimon settings actions.
4. Merge with existing instructions, preserving other preferences and respecting applicable character limits, then save.
5. Have the user verify the saved instructions against the source in ChatGPT itself. If behavioral verification is desired, have the user use a fresh ChatGPT conversation. Do not delegate account-level settings inspection to Codex.

If the instructions are already installed correctly, leave them unchanged. Project-specific instructions take precedence where applicable. The Custom Instructions file is a derived integration, not a competing governing source.

### Codex Installation

Install the [Optimon skill](skills/optimon/SKILL.md) at user scope for each separate local Codex execution environment (desktop, CLI or IDE where supported). Verify the installed client supports the location before installing.

| Environment | User-level skill directory |
| --- | --- |
| macOS | `~/.agents/skills/optimon/` |
| Windows (native) | `%USERPROFILE%\.agents\skills\optimon\` |
| Linux (including Rotom) | `~/.agents/skills/optimon/` |
| WSL (if used) | `~/.agents/skills/optimon/` within the Linux environment |

**Default procedure: Install, Update, and Verify.** Use one combined operation for first-time installation, maintenance and routine verification. Open a local Codex conversation on the intended machine as the intended user and submit this scoped request:

> Install, update, and verify the Optimon skill from https://github.com/jaredwines/optimon.
>
> Follow the latest repository README installation and verification guidance.
>
> Verify the execution environment, supported user-level skill location and existing authorized GitHub access. Resolve the latest applicable authorized revision once. Inspect the current installation and compare it with `skills/optimon/SKILL.md` at that revision. If absent, install it; if outdated, update it; if already correct, leave it unchanged. Use the same revision and verified findings throughout the combined operation.
>
> Inspect applicable local skill discovery locations and active local integrations. Remove obsolete methodology skill installations and obsolete invocation references only where clearly identified, within scope and permitted. Stop and report ambiguous conflicts, unexpected local modifications or changes requiring separate authorization.
>
> Complete the applicable checks in Installation Verification as part of this operation: verify exact installed content using Git blob hashes, source revision, ownership, skill discovery where supported, canonical methodology and optional audit accessibility, and preservation of functionality and safeguards. Reuse valid checks and repeat only those affected by changes.
>
> Use existing authorized GitHub access and local filesystem operations only. Do not use browser control, inspect ChatGPT settings, create backups, retain duplicate skills, run unnecessary behavioral tests or initiate a planning or audit cycle.
>
> Preserve unrelated files, skills, AGENTS.md instructions, project and machine safeguards, permissions, sandbox settings and configuration. On managed servers, including Rotom, follow all applicable operational and repository safeguards.
>
> I authorize this targeted user-level installation, update, cleanup and verification only. Do not modify repositories, AGENTS.md, unrelated content, services, permissions or network configuration.
>
> Report the action taken (installed, updated or unchanged), installed path, source revision, installed and authoritative Git blob hashes, individual verification results, overall status, untested behavior and any limitations.

A successful combined operation does not require a separate routine verification request. If discovery is unverified because the current skill catalog predates installation, confirm discovery in a fresh catalog without repeating completed checks unnecessarily. Use standalone read-only verification below when changes are not authorized or independent troubleshooting is needed.

Alternatively, manually copy the `skills/optimon/` directory from an identified authorized repository revision into the supported user-level skill directory, following the same preflight, preservation and verification requirements. Do not overwrite existing content blindly. When refreshing an existing skill, verify the updated installation and ensure no duplicate active skills remain.

No global or repository-specific `AGENTS.md` changes are required by this design. If discovery or proactive suggestions prove unreliable, evaluate a minimal persistent trigger only after testing and separate authorization. Codex Cloud is a separate execution environment; verify skill support, eligibility, installation mechanism and source access before relying on it.

### Installation Verification

Verify ChatGPT and Codex independently. ChatGPT account-level Custom Instructions are checked by the user in ChatGPT, not by Codex. Routine Codex verification uses authorized GitHub access and local filesystem checks only; browser control is unnecessary and must not be used for this operation.

The following checks apply to the combined procedure above. For independent troubleshooting or verification without authorization to change files, submit this standalone read-only request on the intended machine instead:

> Perform read-only verification of the installed Optimon skill against the latest applicable authorized revision from https://github.com/jaredwines/optimon.
>
> Verify the correct user-level installation path and ownership, exact Git blob hash match with `skills/optimon/SKILL.md`, skill discovery where supported, absence of obsolete or duplicate methodology skill installations and obsolete invocation references in applicable active local integrations, canonical methodology and optional audit accessibility, and preservation of functionality and safeguards through source comparison.
>
> Use existing authorized GitHub access and local filesystem operations only. Do not use browser control, inspect ChatGPT settings, modify anything, perform unnecessary behavioral tests or initiate a planning or audit cycle.
>
> Report the installed path, source revision, installed and authoritative Git blob hashes, individual pass/fail results, overall status and any limitations. Distinguish verified checks from untested or unavailable checks.

Resolve the authorized source revision once and use it consistently for the skill, methodology and audit. Compare the raw installed file's Git blob hash (for example, `git hash-object --no-filters <path>` where available) with the authoritative blob hash. Check applicable discovery locations and targeted active configuration, not unrelated files or historical archives. If the current conversation's skill catalog predates installation, report discovery as unverified until a fresh catalog is available; do not claim activation from file presence alone. An exact source match verifies content, not independent behavioral compliance.

Behavioral verification is separate and optional for routine installation or update. If explicitly requested or needed to investigate a material defect, use proportionate tests in a fresh conversation with authorization for any additional action. Examples:

- “Use Optimon to make a plan for a sample application. Do not execute it.”
- “Apply the Cumulative Quality and Integrity Audit to two supplied hypothetical revisions.”
- “Explain the difference between a Java class and an interface.”

In Codex, verify skill discovery through supported non-browser capabilities; have the user check `$optimon` in the skill selector where applicable. For broader behavioral testing, assess explicit and substantive planning requests, implied planning suggestions without unsolicited cycles, ordinary questions without unnecessary retrieval, revision and combination preservation, optional audit requests and suggestions, context reuse, revision refresh, unavailable-source recovery, project-specific conflicts, and no unauthorized implementation or corrective writes. Check actual interactive controls where supported and equivalent text alternatives otherwise. Use observable results, not self-reported compliance alone. Do not require browser control or unrelated account inspection for these tests.

The methodology also supports natural-language requests to create, edit, combine, simplify and validate plans. When planning or plan refinement is clearly implied but not yet requested, ChatGPT may offer a context-specific planning button where supported, or a concise text alternative. Explicit planning requests are handled directly. Planning buttons initiate planning only; they do not authorize implementation.

Use `Optimon: [action and scope]` for controls associated with the planning methodology and its optional audit, such as `Optimon: Plan minimal integration`, `Optimon: Audit cumulative quality`, and `Optimon: Authorize README update`. Labels must distinguish planning, auditing, implementation authorization and recovery. The prefix identifies the methodology family, not a requirement to run another planning cycle. Use equivalent wording in text alternatives where appropriate.

### Read-only Codex Onboarding

Use this optional request in the intended native Codex environment when you want to establish Optimon's readiness without installing, updating or executing the methodology:

> Initialize and verify Optimon using its authoritative repository at https://github.com/jaredwines/optimon.
>
> Follow the repository's current onboarding and Codex verification guidance. Verify the actual execution environment and user, project identity, applicable source revision, authorized source access, installed skill location and integrity, discovery where supported, capabilities, permissions and applicable project and machine safeguards. Retrieve the canonical planning methodology; retrieve the optional cumulative audit source only when applicable to the requested check. Distinguish observed readiness from untested behavior.
>
> Perform read-only onboarding using existing authorized GitHub access and local filesystem inspection. Do not use browser control, Computer Use or browser automation. Do not inspect ChatGPT settings, install, update, repair or remove integrations, modify files, repositories, settings, permissions or systems, or initiate a planning or audit cycle. Preserve existing instructions and integrations.
>
> Report verified capabilities, source revisions, operational readiness, individual verification results, limitations and any necessary separately authorized next steps.

Reuse applicable installation verification evidence and check only what is needed for the requested onboarding. Do not repeat successful checks unnecessarily or require onboarding before ordinary planning or audit requests. Use the existing combined installation procedure for authorized changes and the standalone read-only verification procedure for independent installation checks. Onboarding does not grant write authorization or require UCIT retrieval during ordinary use.

### Troubleshooting and Rollback

If a skill cannot be discovered, check the installed location, name, supported client version and account or environment eligibility. The skill contains instructions only: no MCP server, scripts, hooks, credentials, additional permissions or network configuration. Installation does not grant access to canonical sources; use an existing authorized GitHub connection, verified checkout, permitted HTTPS access or complete user-supplied source. Never weaken security restrictions to enable retrieval. Do not use in-app browser control, Computer Use or browser automation for Optimon source retrieval or recovery; disclose unavailable access and request authorized access or the applicable complete source. Ordinary web research and independently authorized project-specific execution methods remain subject to applicable governing instructions.

If a source cannot be retrieved, disclose the failure and recover authorized access or provide the complete raw source. Do not represent an unverified historical checkout as current. Keep the existing working integration if the new one is unavailable.

If rollback is separately authorized, restore the exact prior Custom Instructions or prior skill version from an identified recoverable revision in Git history. Do not create local backup or duplicate skill installations during a routine update. If the skill was newly installed, remove only that installation from discovery; preserve unrelated content. Do not modify other instructions, repositories or settings.

Repository preparation, installation, activation, source access and behavioral verification are distinct. Repository updates do not automatically change installed skills, Custom Instructions or downstream projects. Refresh installed integrations when their source files change and the refresh is authorized; retrieve the applicable canonical methodology or audit revision during use. No installation or activation is implied by these files.

## Usage

Provide the canonical source to an AI or enable authorized retrieval of the file from this repository. Identify the applicable Git revision, where verifiable, and specify the planning objective and constraints. For example:

- Apply the Optimon Planning Methodology to create a plan for this objective.
- Apply the process to revise this existing plan, preserving unaffected requirements and decisions.
- Apply the process to combine these plans into one coherent implementation plan.
- Use Optimon to make a plan, or select `$optimon` in a supported client with the skill installed.
- Apply the Cumulative Quality and Integrity Audit to the accessible successive revisions of this project.

For direct integration into prompts, custom instructions, system instructions or runbooks, follow the canonical adaptation rules. Where space is limited, use a source-reference instruction only if the destination can retrieve the methodology. Disclose unavailable access rather than claiming canonical compliance.

## Optional Cumulative Audit

The [Cumulative Quality and Integrity Audit](cumulative-quality-and-integrity-audit.md) is an independent, optional companion for reviewing the combined results of successive planning and implementation cycles. It assesses preservation, regressions, cumulative complexity, scope control and planning efficiency using accessible evidence.

Provide the audit source or enable authorized retrieval when requesting an audit, for example: "Apply the Cumulative Quality and Integrity Audit to the successive revisions of this project." Audits are read-only unless corrective changes are separately authorized. They do not add mandatory planning stages, routine retrieval or audit cycles.

The audit has undergone conceptual review; independent behavioral testing remains outstanding. ChatGPT recognizes natural-language requests for cumulative quality or degradation checks and offers an audit when meaningful cumulative risk arises, using an interactive control where supported or a concise text alternative.

## Maintenance

Keep the methodology independent of individual projects. Use Git history to identify and recover revisions. Modify the canonical source only with explicit authorization, preserve valid requirements and safeguards, and verify saved content against the intended revision. Derived formats are not competing authoritative sources. Repository updates do not automatically authorize changes to downstream projects.

**Codex Integration Management**

Before applying or adopting the Universal Codex Integration Template, retrieve its complete current authoritative blacklist and verify the actual target repository's stable identity. Stop affected template work if excluded or unverified.

Use https://github.com/jaredwines/universal-codex-integration-template for applicable Codex integration creation, improvement and maintenance. Retrieve codex-integration-template.md at its applicable authorized revision and follow its adaptation, preservation and verification requirements. Respect project-specific authority, permissions and safeguards.

Retain existing integrations when no meaningful improvement is justified. Adoption does not independently authorize modifications or introduce a runtime dependency. Retrieve the template only for applicable integration work, not ordinary skill execution.

## Validation Status

The methodology and audit have undergone conceptual review and an unblinded, same-conversation exercise covering ten successive planning cycles and ten cumulative audit scenarios. The reported findings matched the seeded expectations, but the same assistant generated and evaluated the scenarios; independent detection accuracy and operational reliability were not established. Independent AI compliance across models and conversations remains unverified. Repository access and remote read-back must be confirmed in the actual destination before storage is reported complete.

The Custom Instructions and skill are prepared integration sources, not proof of installation or activation. Verify integration structure, source fidelity and repository persistence separately from actual discovery, source retrieval, natural-language activation, control support and independent cross-platform behavior. Cloud availability and account eligibility require environment-specific verification.

<!--
AI ONBOARDING — AI ASSISTANTS ONLY

For applicable onboarding, initialization or installation verification, identify the target repository, branch, requested task and applicable revision. Retrieve the complete raw universal-ai-planning-process.md through authorized access for methodology use; retrieve cumulative-quality-and-integrity-audit.md only when an audit is requested or applicable, and chatgpt-custom-instructions.txt when integrating or verifying ChatGPT settings. Retrieve skills/optimon/SKILL.md when verifying or maintaining the Codex integration. Consult Canonical Source, Installation, Usage and Optional Cumulative Audit above. Reuse verified context and report readiness, source revision, unavailable required sources and limitations when explicitly onboarding. For Codex installation, updates and routine verification, prefer the combined Install, Update, and Verify procedure in Installation when authorized; retain standalone read-only verification when changes are not authorized. Use only authorized GitHub access and local filesystem operations; never use browser control or inspect ChatGPT settings as part of those operations. Keep routine source and discovery checks separate from optional behavioral testing. A repository file does not prove settings activation or behavioral compliance.

Respect project-specific governing instructions and platform permissions. This README is navigational documentation, not a competing authority. Do not claim canonical compliance without retrieving the applicable source, invent missing evidence, initiate unrelated operations or infer write authorization from this guidance.
-->

<!--
AI MAINTENANCE — AI ASSISTANTS ONLY

For applicable maintenance, establish the target, current revision, scope and authorization. Retrieve the affected authoritative sources, existing raw README and relevant history. Follow the canonical methodology and its adaptation rules where applicable, scaling effort to risk. Preserve valid requirements, execution safeguards, unique content, historical evidence, meaningful headings, links and recoverable history. Keep derived integrations aligned with the canonical source; do not modify it without explicit authorization. The optional cumulative audit remains read-only unless corrective work is separately authorized; do not initiate another mandatory planning or audit cycle solely because this guidance is read.

For authorized README changes, retain the existing state when no meaningful improvement is justified; keep navigation accurate without duplicating governing instructions. Use diagrams and charts only when useful, with verified sources, accessible labels and non-misleading data and scales where applicable. Verify syntax, readability and rendering when possible; disclose unverified rendering. Confirm current revisions, use revision-aware writes, verify complete saved content and affected references, and report actual changes, blockers and untested behavior. Preserve complete unsaved work if persistence fails and reconcile conflicts before retrying. Do not introduce dependencies, change downstream settings or unrelated sources, or treat planning as authorization. HTML comments are not private storage.

For presentation-affecting README changes, verify the affected rendered sections at representative narrow and desktop widths and in light and dark themes where supported. Use authorized non-browser rendering or preview artifacts; do not use in-app browser control, Computer Use or browser automation for these checks. Check visual hierarchy, spacing, wrapping, table and code-block overflow, navigation, legibility and applicable accessibility requirements, including diagram and chart readability, label wrapping and alignment where relevant. Distinguish source-based checks from actual rendered verification; disclose any unavailable or unverified previews.
-->

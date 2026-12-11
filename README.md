# 10-Step Planning

A reusable, platform-independent methodology for creating, editing, iterating, combining, simplifying and validating AI-assisted implementation plans. Also known as the Universal AI Planning Process, or simply the 10 Steps.

## Canonical source

[10-Step Planning Methodology](universal-ai-planning-process.md) is the single authoritative methodology. It contains the objective, ten planning stages, execution rules and canonical adaptation rules. This README is navigational documentation, not a separate governing source.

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

## Usage

Provide the canonical source to an AI or enable authorized retrieval of the file from this repository. Identify the applicable Git revision, where verifiable, and specify the planning objective and constraints. For example:

- Apply the 10-Step Planning Methodology to create a plan for this objective.
- Apply the process to revise this existing plan, preserving unaffected requirements and decisions.
- Apply the process to combine these plans into one coherent implementation plan.

For direct integration into prompts, custom instructions, system instructions or runbooks, follow the canonical adaptation rules. Where space is limited, use a source-reference instruction only if the destination can retrieve the methodology. Disclose unavailable access rather than claiming canonical compliance.

## Optional Cumulative Audit

The [Cumulative Quality and Integrity Audit](cumulative-quality-and-integrity-audit.md) is an independent, optional companion for reviewing the combined results of successive planning and implementation cycles. It assesses preservation, regressions, cumulative complexity, scope control and planning efficiency using accessible evidence. Provide the audit source or enable authorized retrieval when requesting an audit, for example: "Apply the Cumulative Quality and Integrity Audit to the successive revisions of this project." Audits are read-only unless corrective changes are separately authorized. They do not add mandatory planning stages, routine retrieval or audit cycles. The audit has undergone conceptual review; independent behavioral testing remains outstanding. ChatGPT recognizes natural-language requests for cumulative quality or degradation checks and offers an audit when meaningful cumulative risk arises, using an interactive control where supported or a concise text alternative.

## Maintenance

Keep the methodology independent of individual projects. Use Git history to identify and recover revisions. Modify the canonical source only with explicit authorization, preserve valid requirements and safeguards, and verify saved content against the intended revision. Derived formats are not competing authoritative sources. Repository updates do not automatically authorize changes to downstream projects.

## Validation status

The methodology and audit have undergone conceptual review and an unblinded, same-conversation exercise covering ten successive planning cycles and ten cumulative audit scenarios. The reported findings matched the seeded expectations, but the same assistant generated and evaluated the scenarios; independent detection accuracy and operational reliability were not established. Independent AI compliance across models and conversations remains unverified. Repository access and remote read-back must be confirmed in the actual destination before storage is reported complete.

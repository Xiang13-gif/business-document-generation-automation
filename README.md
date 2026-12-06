# Business Document Generation Automation

A focused commercial credit demo: generate a draft memo and document checklist, trace the material inputs, and stop approval when required evidence is missing.

**[Open the live demo](https://xiang13-gif.github.io/business-document-generation-automation/)** · [End-to-end CreditFlow case](https://github.com/Xiang13-gif/business-credit-system-enhancement-case-study) · [Personal portfolio](https://xiang13-gif.github.io/Xiang13.github.io/)

> Independent portfolio project with synthetic data. Generated documents are examples, not authorised credit decisions or bank documents.

## Start here: follow one document from evidence to review

| Step | Try it | What to look for |
| --- | --- | --- |
| 1. See a blocked draft | [Credit Memo Studio](https://xiang13-gif.github.io/business-document-generation-automation/memo/) | Select `CASE-1007`. Check what evidence is missing and why the draft cannot be approved. |
| 2. Review an evidence-ready case | [Credit Memo Studio](https://xiang13-gif.github.io/business-document-generation-automation/memo/) | Select `CASE-1006`. Inspect sources, mark evidence-ready sections reviewed, and compare versions. |
| 3. Check handoff readiness | [Document checklist](https://xiang13-gif.github.io/business-document-generation-automation/checklist/) · [Data lineage](https://xiang13-gif.github.io/business-document-generation-automation/data-governance/) | Compare missing, verified and waived documents. Trace a critical field to its downstream use. |

## What the demo makes visible

- The relationship between a case, a rule, a required document and the evidence behind it.
- The distinction between generating a draft, verifying its evidence and allowing approval.
- An exception path for missing material evidence, instead of inventing or silently passing it.
- How a controlled rule or data change can affect document output and downstream review.

Read the [business requirements](./docs/04-business-requirements.md), [document and approval rules](./docs/06-business-rules-and-approval-matrix.md), [data dictionary](./docs/07-data-dictionary.md) and [UAT evidence](./docs/08-uat-test-cases.md). See the [document library](./docs/) for supporting material.

The application shares supporting modules with CreditFlow. Start here for **document evidence and review**; start with [CreditFlow BA Toolkit](https://github.com/Xiang13-gif/business-credit-system-enhancement-case-study) for **case workflow, delivery assurance and release**.

## Run locally

Use Node.js 22+ and pnpm 11.7.0. Run `pnpm install --frozen-lockfile`, then `pnpm run dev` and open `http://127.0.0.1:3000`. Run `pnpm run check` for the repository's lint, type and build checks.

Built with Next.js, TypeScript and Tailwind CSS with synthetic fixtures and browser-local state. It does not send data to real banking systems, validate against internal bank policy, or issue production documents. See [references and boundaries](./docs/11-references-and-boundaries.md).

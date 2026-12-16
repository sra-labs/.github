<p align="center">
  <a href="https://sra-xi.vercel.app">
    <img src="https://raw.githubusercontent.com/sra-labs/SRA/main/assets/brand/banner.png" alt="SRA Labs: Requirements you can ship" width="100%">
  </a>
</p>

<h1 align="center">SRA Labs</h1>

<h3 align="center">
  Requirements documents you can ship.<br>
  Drafted, checked and traced to your code.
</h3>

<p align="center">
  <a href="https://sra-xi.vercel.app"><b>Open SRA</b></a> ·
  <a href="https://github.com/sra-labs/SRA">Repository</a> ·
  <a href="https://www.npmjs.com/package/sra-srs-cli">npm</a> ·
  <a href="https://github.com/sra-labs/SRA/blob/main/CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/sra-labs/SRA/discussions">Discussions</a>
</p>

---

## What we build

**SRA, the Smart Requirements Analyzer.** It turns rough notes or an old specification into a
clear, reviewed requirements document, in the industry standard or company template you choose,
and keeps that document matched to the code that implements it.

## How it works

1. **Describe the system.** Write it in plain words or upload an existing file.
2. **SRA drafts and checks the document.** Every section is written, then reviewed before you see it,
   and every requirement gets one stable ID.
3. **Review, approve and trace.** Comment with your team, freeze an approved baseline, and see which
   files implement each requirement.
4. **Export anywhere.** Word, PDF, Markdown, spreadsheets and ReqIF, or let your coding assistant
   read the specification over MCP.

## Formats

| Format | Use it for |
|---|---|
| IEEE 830 | The classic software requirements specification |
| ISO/IEC/IEEE 29148 | Requirements with rationale, source and verification method |
| Volere | Use-case driven requirement shells with measurable fit criteria |
| Agile PRD | Product requirements with personas, user stories and release slices |
| Validation document sets | Linked user requirements, functional requirements, design and test documents with a traceability matrix |
| Your own template | Turn an existing company document into a template for your organization |

## Products

| | | |
|---|---|---|
| **SRA web app** | Write, review and approve requirements documents with your team. | [sra-xi.vercel.app](https://sra-xi.vercel.app) |
| **SRA CLI** | Generate, sync, trace and verify specifications from your terminal. | [`npm install -g sra-srs-cli`](https://github.com/sra-labs/SRA/tree/main/cli) |
| **SRA API** | The OpenAPI description of the SRA API. | [openapi.yaml](https://github.com/sra-labs/SRA/blob/main/openapi/openapi.yaml) |

## Get started in a minute

```bash
npm install -g sra-srs-cli     # needs Node.js 26 or newer
sra auth login                 # sign in to your SRA account
sra analyze requirements.md --format iso29148
```

Use your own AI provider key: Google Gemini, OpenAI, Anthropic Claude, xAI Grok or Groq.

## Open repositories

| Repository | What it holds |
|---|---|
| [`SRA`](https://github.com/sra-labs/SRA) | The CLI source, the API description and the release notes. MIT licensed. |

The SRA web app and backend are developed in a private repository.

## Help and contact

- **Question or idea:** [start a discussion](https://github.com/sra-labs/SRA/discussions)
- **Bug or feature request:** [open an issue](https://github.com/sra-labs/SRA/issues/new/choose)
- **Security problem:** see the [security policy](https://github.com/sra-labs/SRA/blob/main/SECURITY.md)
- **Everything else:** the contact details are on the [website](https://sra-xi.vercel.app/about#contact)

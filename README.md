# ABAP Best Practices for AI Assistants and Developers

A compact ABAP coding standard for classic ABAP on **SAP ECC and S/4HANA**, written so that both people and AI assistants (Claude, GitHub Copilot, Cursor, ChatGPT and others) can follow it.

AI assistants often don't write ABAP very well. The code may seem to work, but it is sometimes poorly written, with too much code in one place and no clear architecture.

This guide is based on years of experience writing ABAP. It doesn't cover every type of development: it came out of a full refactoring of AI-generated code in a real project. It is meant to grow with more patterns and examples, so feel free to contribute.

**[Read the workbook](ABAP_Best_Practices_Workbook.md)**

> 🇧🇷 Padrão de boas práticas em ABAP, escrito em inglês, para desenvolvedores e assistentes de IA. Funciona para escrever e revisar código em SAP ECC e S/4HANA.

## Why use it

- **Short enough to read in one sitting**, and to fit in an AI assistant's context.
- **Every rule has an ID** (for example `MET-03`), so code reviews can cite it.
- **Clear rule strength:** MUST or SHOULD.
- **Avoid / Prefer examples** in ABAP.
- **A self-check list** to run before delivering code.

## What is covered

| Topic | Sections |
|---|---|
| Working method: read before changing, never invent objects | 1 |
| Clean code: layout, method size, variables, naming | 2 to 4 |
| Classes and layered architecture | 5 |
| Performance and database access (`SELECT`, `FOR ALL ENTRIES`) | 6 |
| Transaction control, `COMMIT WORK`, BAPIs | 7 and 8 |
| Types, messages, exceptions | 9 |
| Application log and parallel processing | 10 |
| Security and authorization checks | 11 |
| ABAP Unit testing | 12 |
| Extensibility, BAdIs and safe refactoring | 13 |
| Self-check before delivering | 14 |

## How to use it

### With an AI assistant

Copy `ABAP_Best_Practices_Workbook.md` into your project, then point your tool to it:

| Tool | Where to reference it |
|---|---|
| Claude Code | add `@ABAP_Best_Practices_Workbook.md` to `CLAUDE.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Cursor | a rule in `.cursor/rules/`, or `AGENTS.md` |
| Chat assistants | attach the file to the conversation or project |

Then ask, for example:

```text
Review this class against the ABAP Best Practices Workbook and cite the rule IDs.
```

### As a team standard

Use the rule IDs in code reviews and the checklist in section 14 before each transport. Your client's development standard and the convention of the object being changed take priority over this document (see section 0).

## Contributing

Issues and pull requests are welcome. When proposing a rule, include:

1. The problem it prevents.
2. Its strength (MUST or SHOULD).
3. An example with fictitious `demo` objects. Never include client code or data.

## Disclaimer

This is a community document. It is not affiliated with or endorsed by SAP. SAP, ABAP and S/4HANA are trademarks of SAP SE.

## License

Released under [CC0 1.0 Universal](LICENSE). You can copy, adapt and use it for any purpose, with no attribution required.

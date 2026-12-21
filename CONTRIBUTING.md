# Contributing to PDF Editor

Thanks for your interest in contributing! Bug reports, feature ideas, translations, and pull requests are all welcome.

By contributing, you agree that your contributions are licensed under the project's [MIT License](LICENSE).

## Ground Rule: Everything Stays in the Browser

The core promise of this project is privacy: **PDF files are processed entirely on the client and never uploaded to a server.** Please keep it that way. Pull requests that send document contents to an external service (an API, analytics, a backend for conversion, etc.) will not be accepted.

## Reporting Bugs

Before opening an issue, search the [existing issues](https://github.com/humamalamin/pdf-editor/issues) to avoid duplicates. A good bug report includes:

- What you did, what you expected, and what actually happened
- Which tool you used (Edit, Compress, Merge, ...)
- Browser and operating system
- Screenshots or console errors, if any

**Please don't attach confidential PDFs.** If a bug only shows up with a specific file, try to reproduce it with a sample document first.

## Suggesting Features

Open an issue describing the problem you want solved and how you imagine it working. For larger changes, please discuss them in an issue before starting work, so your effort isn't wasted.

## Development Setup

### Prerequisites

- **Node.js** `>=26.12.1 <27` (see `engines` in `package.json`)
- **pnpm** `12.15.0` (see `packageManager` in `package.json`; `corepack enable` sets it up)

### Getting Started

```bash
git clone https://github.com/<your-username>/pdf-editor.git
cd pdf-editor
pnpm install
cp .env.example .env.local   # optional: only needed for site URL / Supabase settings
pnpm dev
```

Then open [http://localhost:3000](http://localhost:3000).

`pnpm dev` and `pnpm build` automatically copy the PDF.js worker into `public/` (via `scripts/copy-pdf-worker.mjs`), so there is no extra step.

### Before Opening a Pull Request

```bash
pnpm lint
pnpm build
```

Both must pass. Also test your change manually in the browser with a few different PDFs (multi-page, scanned, with forms, etc.) where relevant.

## Project Structure

| Path | What's inside |
| --- | --- |
| `src/app/(en)`, `src/app/(id)` | Pages for English and Bahasa Indonesia |
| `src/components` | React components (editor, tools, dialogs) |
| `src/lib` | PDF logic (compress, redact, convert, signatures, ...) |
| `src/lib/tools.ts` | List of tools, their categories, and URLs |
| `src/i18n/dictionaries` | UI text: `en.ts` and `id.ts` |

## Translations

The app supports **English** and **Bahasa Indonesia**. Any text shown to users must be added to **both** `src/i18n/dictionaries/en.ts` and `src/i18n/dictionaries/id.ts`. Don't hard-code UI strings in components.

## Pull Request Workflow

1. Fork the repository and create a branch from `main`:
   ```bash
   git checkout -b feat/short-description
   ```
2. Make your changes, keeping each pull request focused on one thing.
3. Commit using [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat: add rotate page tool`
   - `fix: keep text position after zoom`
   - `docs: update setup steps`
   - `refactor:`, `perf:`, `chore:` for other changes
4. Push your branch and open a pull request against `main`. Describe what changed and why, link related issues (e.g. `Closes #12`), and add screenshots for UI changes.

## Code Style

- TypeScript and React function components
- Styling with Tailwind CSS utility classes
- Follow the patterns already used in nearby code
- Keep heavy work (PDF parsing, rendering) off the main render path where possible, so the UI stays responsive

## Questions

Not sure about something? Open an issue and ask. There are no silly questions.

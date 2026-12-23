# AI Agent Instructions

This document provides technical context for AI coding assistants (like GitHub Copilot, Cursor, Cline, etc.) working on this project.

**📝 IMPORTANT: Keep This File Updated**

When making significant changes to the project, **always update this AGENTS.md file** to reflect:

- New dependencies or tools added
- Changes to development workflows or scripts
- New architectural patterns or conventions
- Updates to CI/CD pipelines
- New configuration files or their purposes
- Changes to code style guidelines or formatters

**Note**: Detailed step-by-step contribution instructions and user-facing documentation belong in CONTRIBUTING.md and README.md respectively. This file provides technical context and conventions that AI agents need to work effectively on the codebase.

This ensures future AI assistants have accurate context about the project.

## Project Overview

**rspress-language-tabs** is a TypeScript-based Rspress v2 component library that provides tabbed code examples with programming language icons from Simple Icons.

- **Language**: TypeScript (ESM)
- **Framework**: React 18/19
- **Build Tool**: Bun (`bun build --dts`)
- **Package Manager**: Bun (version pinned via `packageManager` in the root `package.json`)
- **Formatter**: `bun fmt` (Bun's built-in, Prettier-compatible formatter)
- **Linter**: `bun lint` (Bun's built-in linter)
- **Target**: Rspress v2.x
- **Structure**: Monorepo with Bun workspaces

## Key Features

1. **Language Icons**: Automatically displays icons for 40+ programming languages
2. **Dark Mode Support**: Icons adjust colors for light/dark themes using Rspress's `useDark()` hook
3. **TypeScript**: Fully typed with exported type definitions
4. **Zero Config**: Works out of the box in Rspress projects

## Architecture

### Monorepo Structure

```
rspress-language-tabs/
├── packages/
│   ├── rspress-language-tabs/    # Main plugin package (published to npm)
│   │   ├── src/                   # Plugin source code
│   │   ├── dist/                  # Built output
│   │   ├── package.json           # Plugin package config and build script
│   │   └── tsconfig.json          # TypeScript config
│   └── website/                   # Documentation website
│       ├── docs/                  # Documentation content
│       ├── rspress.config.ts      # Rspress config
│       └── package.json           # Website dependencies
├── package.json                   # Monorepo root (private)
├── bun.lock                       # Lockfile for all packages
└── .github/workflows/             # CI/CD workflows
```

### Component Structure

```
LanguageTabs (Container)
  ├── Uses Rspress's <Tabs> component
  ├── Maps each LanguageTab child to a Rspress <Tab> and sets its `label`
  └── The label renders the language icon alongside the tab text

LanguageTab (Individual Tab)
  └── Wraps Rspress's <Tab> component; inside LanguageTabs only its props are read
```

### Icon System

- Icons from `simple-icons` package (40+ languages)
- `getLanguageIcon()` function returns React SVG elements
- `adjustColorForDarkMode()` ensures visibility in dark mode
- Supports language aliases (js→javascript, py→python, etc.)

### Dark Mode

The plugin uses Rspress's `useDark()` hook to detect theme:

```typescript
const isDark = useDark();
const icon = getLanguageIcon(language, { isDark });
```

Color adjustment logic:

- Very dark colors (brightness < 50): Boost by 2.5x + add base 100
- Moderately dark (50-127): Boost by 2.0x
- Light colors: Slightly dim by 0.9x

## Development Guidelines

### Code Style

This project formats everything with **`bun fmt`** and lints with **`bun lint`**, both built into Bun:

- **`bun fmt`**: Formats TypeScript, JavaScript, JSON, YAML, TOML, Markdown, and MDX, and sorts imports
- **`bun lint`**: Lints TypeScript and JavaScript with Bun's default rules plus the equivalents of Biome's recommended rules, which it replaced. Suppress a finding with `// eslint-disable-next-line <rule> -- <reason>` (`biome-ignore` comments do nothing)

Use TypeScript for all source files, prefer functional components with hooks, and export types for public API.

**Formatting and Linting Commands:**

```bash
bun run format              # Format all files with bun fmt
bun run format --check      # Check formatting without writing changes
bun run lint                # Lint code with bun lint
bun run fix                 # Apply lint fixes, then format
bun run ci                  # Check formatting, lint and build, as CI does
```

**Configuration Files:**

- `bunfig.toml` - `[fmt]` section configures `bun fmt`: import sorting, ignored files (the auto-generated CHANGELOG.md), and Markdown/MDX overrides. `[lint]` section configures `bun lint`'s rules

### Commit Messages

**IMPORTANT**: This project uses **Conventional Commits** for automated releases.

Format: `<type>[optional scope]: <description>`

Common types:

- `feat`: New feature (minor version bump)
- `fix`: Bug fix (patch version bump)
- `docs`: Documentation changes
- `chore`: Maintenance tasks
- `refactor`: Code refactoring
- `perf`: Performance improvement

Breaking changes: Add `!` after type (e.g., `feat!: change API`)

**CI automatically validates** commit messages. Non-compliant commits will fail the build.

### Dependency Management

This is a **Bun workspace monorepo** following conventional patterns:

- Root `package.json` is private and manages the workspace
- Each package in `packages/` is self-contained
- Use **Bun catalog** for shared dependencies like `@rspress/core`
- Catalog defined in root `package.json`:
  ```json
  "workspaces": {
    "packages": ["packages/*"],
    "catalog": {
      "@rspress/core": "2.2.0"
    }
  }
  ```
- Website uses `"rspress-language-tabs": "workspace:*"` to reference the plugin
- Install deps from root: `bun install` (installs all workspaces)
- Install package-specific deps: `cd packages/<package> && bun add <dep>`
- Update catalog version in one place to update everywhere

### Testing

Manual testing via `website`:

```bash
bun install                         # Install all workspace dependencies
bun run build                       # Build plugin
cd packages/website
bun run dev                         # Test at http://localhost:3000
```

**Note**: The website uses `workspace:*` to automatically link to the plugin package. After building the plugin, the website can import and use it directly.

Always test:

- Light and dark modes
- New language icons
- TypeScript compilation
- Build output

### Adding New Languages

1. Check icon exists: https://simpleicons.org/
2. Import from simple-icons in `packages/rspress-language-tabs/src/languageIcons.tsx`
3. Add to `languageToIconMap`
4. Add common aliases
5. Add to `SupportedLanguage` type
6. Build plugin: `bun run build`
7. Test in website: `cd packages/website && bun run dev`
8. Update README and CONTRIBUTING.md

Example:

```typescript
import { siNewLang } from "simple-icons";

const languageToIconMap = {
  newlang: siNewLang,
  nl: siNewLang, // alias
  // ...
};
```

## CI/CD

### Workflows

1. **build.yaml**: Runs on PRs and pushes to main
   - Lints commit messages
   - Checks formatting (`bun fmt --check`)
   - Lints code (`bun lint`)
   - Builds the plugin from `packages/rspress-language-tabs`
   - Verifies package contents

2. **release-please.yml**: Automated releases
   - Creates release PRs based on conventional commits
   - Tracks version in `packages/rspress-language-tabs/package.json`
   - Auto-publishes to npm from `packages/rspress-language-tabs` when merged
   - Publish is gated on release-please's path-prefixed output `packages/rspress-language-tabs--release_created`
   - Running the workflow manually with a `tag` input (e.g. `v1.1.2`) publishes that existing release tag and skips release-please. `dry_run` runs every step except the final `npm publish`
   - Uses npm Trusted Publishing (OIDC, no tokens needed)

3. **deploy-website.yml**: Deploys documentation to GitHub Pages
   - Triggers on pushes to main or manual workflow dispatch
   - Builds the plugin first
   - Builds the website from `packages/website` (workspace dependency auto-resolves)
   - Deploys to GitHub Pages at https://maccuaa.github.io/rspress-language-tabs/
   - Uses GitHub Pages environment with OIDC authentication

### Release Process

1. Merge PRs with conventional commits to main
2. Release Please creates/updates a release PR
3. Review the changelog in the PR
4. Merge the release PR
5. GitHub Action automatically publishes to npm

If a release exists on GitHub but is missing from npm, run the **Release Please** workflow manually (Actions → Run workflow) with the release `tag`. Rehearse with `dry_run` first.

**Do not**:

- Manually bump versions
- Create tags manually
- Run `npm publish` locally

## Important Files

- `packages/rspress-language-tabs/src/languageIcons.tsx` - Icon utilities and mappings
- `packages/rspress-language-tabs/src/LanguageTabs.tsx` - Main components
- `packages/rspress-language-tabs/package.json` - Plugin package config (published to npm) and build script
- `packages/website/` - Documentation website
- `commitlint.config.js` - Commit validation (uses @commitlint/config-conventional)
- `release-please-config.json` - Release automation config
- `.release-please-manifest.json` - Current version tracking
- `bunfig.toml` - Bun configuration (isolated linker, `bun fmt` and `bun lint` settings)

## Common Tasks

### Add Dark Mode Support to Icons

Icons already support dark mode via `isDark` prop. The `useDark()` hook detects theme automatically.

### Update Rspress Version

Update catalog in root `package.json`, then run `bun install`.

### Fix Formatting and Lint Errors

```bash
bun run fix     # Applies lint fixes, then fixes formatting
bun run ci      # Checks formatting, lint errors and the build
```

### Validate Commits Locally

```bash
bun run lint:commits  # Checks last 10 commits
```

## Gotchas

1. **Icon colors**: Very dark icons need special handling in dark mode. Use `adjustColorForDarkMode()`.
2. **Workspace structure**: Root package + website. Don't install deps in wrong location.
3. **Bun vs npm**: Use Bun for dev, but npm for publishing (configured in CI).
4. **Conventional commits**: Commit validation runs in CI. Bad commits = failed build.
5. **Release Please**: Only works with conventional commits. Random commits won't trigger releases.
6. **`bun fmt`, `bun lint` and scripts**: A `fmt` or `lint` script in `package.json` shadows the built-in command. Formatting uses `format`, and the `lint` script runs `bun lint --no-script` so that it doesn't run itself instead. On Bun older than 1.5, which has no `bun lint`, `bun run lint` loops until you stop it.
7. **Bun version**: `bun fmt` output and `bun lint` rules can change between Bun versions, so the version is pinned in `packageManager` (read by `oven-sh/setup-bun` in CI).
8. **MDX formatting**: Keep the `*.md`/`*.mdx` override in `bunfig.toml` (`embeddedLanguageFormatting = "off"`). Without it, `bun fmt` collapses code fences nested in `<LanguageTab>` and breaks the docs build.
9. **Rspress `Tabs` API**: Since `@rspress/core` 2.0.12, `Tabs`' `values` prop only accepts `{ label, value }` objects. Bare React nodes silently render blank tab labels with every panel showing the first tab's content. `LanguageTabs` therefore sets `label` on each `<Tab>` instead of passing `values`, which works across all 2.x releases. Keep the catalog on a current `@rspress/core` (Renovate PRs that fail the plugin build are a signal, not noise) so the build's type-check catches API changes like this.
10. **release-please outputs**: The package is not at the repo root, so release-please-action only sets path-prefixed outputs (`packages/rspress-language-tabs--release_created`). The bare `release_created` is never set, which silently skipped the publish job for v1.1.1 (a GitHub release with no npm package). Always gate publishing on the prefixed output.
11. **Package README and LICENSE**: They live at the repo root, but `npm publish` runs in `packages/rspress-language-tabs`, so a `prepack` script copies them in (the copies are gitignored). Without it a release ships with no README or license text. Don't add `repository.directory` to the package: npm resolves the README's relative links against it.
12. **Plugin build**: `bun build --dts` (Bun 1.5.0 or later; older versions ignore `--dts` and write no declarations) type-checks `src`, bundles it into `dist/index.js` and writes one `.d.ts` per source file. `--packages external` keeps `react`, `@rspress/core` and `simple-icons` as imports. The `build` script deletes `dist/*.aot.ts`, which `--dts` writes and has no option to skip yet ([oven-sh/bun#51167](https://github.com/oven-sh/bun/issues/51167)). For now Bun leaves that file out anyway and warns that it has type errors (it checks it as `strict`); the warning doesn't fail the build.

## Resources

- [Rspress Documentation](https://rspress.dev/)
- [Rspress Runtime API](https://rspress.dev/api/client-api/api-runtime)
- [Simple Icons](https://simpleicons.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Release Please](https://github.com/googleapis/release-please)

## Questions?

Refer to CONTRIBUTING.md for detailed contribution guidelines, or check the README.md for usage examples.

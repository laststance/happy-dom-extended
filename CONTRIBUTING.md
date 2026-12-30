# Contributing

Thank you for helping make browser application tests work more faithfully in Node.js.

## Before changing behavior

Search [existing issues](https://github.com/laststance/happy-dom-extended/issues) and the research documents before adding a compatibility fix. Include a minimal reproduction, affected Node/Jest/Vitest/Happy DOM versions, expected behavior, actual output, and a link to the relevant standard or upstream report. Never include credentials or private application data. For vulnerabilities, use [SECURITY.md](SECURITY.md). For a test run that hangs, attach the output of [Capture a hang](TESTING.md#capture-a-hang). Out-of-scope follow-ups are [GitHub issues](https://github.com/laststance/happy-dom-extended/issues).

Implement working behavior. Fixed return values and application-specific mocks belong in consumer tests. Preserve upstream implementations that already work. Document browser differences and test the behavior you claim to support.

## Local setup

Install Node.js 24.20.0 (see `.node-version`) and the pnpm 12.31.0 version pinned with integrity in `package.json`. Follow [pnpm's installation guide](https://pnpm.io/installation). The test suite needs ffmpeg and ffprobe on PATH (`brew install ffmpeg`, `sudo apt-get install ffmpeg`, or `choco install ffmpeg --yes`). Verify both with `ffmpeg -version` and `ffprobe -version`. Skia's native install script must run; development also installs node-canvas for foreign-adapter regressions.

```sh
pnpm install --frozen-lockfile
pnpm check
```

The workspace approves the Canvas build script and retains a one-day minimum release age. Avoid disabling lifecycle scripts: a missing native Canvas binary must fail visibly.

## Make a change

1. Create a focused branch from `main`.
2. Add a regression test for the observable behavior; see [TESTING.md](TESTING.md).
3. Put shared compatibility work in `packages/compat`; keep runner configuration and lifecycle connections in the runner package.
4. Update user documentation when configuration, supported behavior, or installation changes.
5. Run `pnpm check` and submit a PR describing the problem, resulting behavior, and verification.

Code and documentation use English. Test names use `test`, describe what breaks when they fail, and compare against literal expected values. Prefer independent readable test procedures, with Arrange/Act/Assert comments. Explain non-obvious functions concisely with JSDoc, including `@returns` and `@example`. Refer to project symbols as `{@link Symbol}`. Prettier uses `semi: false` and ESLint uses `eslint-config-ts-prefixer`.

## Tooling

- `pnpm test`: build, Node regressions, actual Jest and Vitest integration, coverage.
- `pnpm test:package`: install the built tarballs outside the checkout; run the supported Jest and Vitest versions in every Vitest pool, the React product fixture, and the missing-binary guidance check.
- `pnpm typecheck`: TypeScript 7 compiler through the `typescript-compiler` alias. TypeScript 6 remains installed for tools using its JavaScript API.
- `pnpm lint`, `pnpm format:check`, `pnpm sherif`: source and workspace consistency.
- `pnpm check:docs`: every relative link and heading anchor in the tracked documentation resolves, across inline links, images and reference definitions. The Lint workflow runs it, so a broken link blocks a merge. Headings must be plain Markdown, because the check cannot reproduce GitHub's anchor for a heading containing raw HTML. Put example links in a fenced block, and keep an inline code span on one line. The check does not treat a four-space indent as code, because this repository's indented lines are list continuations, and it does not pair backticks across lines, because an unpaired one would then hide real links instead of one line's examples.
- `pnpm health`, `pnpm dupes`, `pnpm dead-code`: Fallow checks. Run `pnpm test` first for health's measured coverage.
- `pnpm check:package`: publint and Are the Types Wrong export/type validation.

Fallow excludes test procedures from complexity and duplication scoring. Duplication scoring also excludes `fixtures/`: the Jest and Vitest consumers repeat the same setup assertions on purpose, and each one is installed from the tarball as an isolated package that cannot import a shared helper. It recognizes callbacks implementing Happy DOM's ICanvasAdapter, the private Worker entry points and the Vitest global setup entry. Its explicitly ignored dependency names (`happy-dom`, `buffer-image-size`, `culori`, `skia-canvas`, and `webidl-conversions`) are runtime imports from the bundled private workspace; the public manifest must declare them even though static per-workspace analysis cannot follow that bundling. Isolated consumers verify their presence and shared Happy DOM class identity. Do not add ignore entries without equivalent evidence.

## Releases

Merging a feature PR to `main` does not publish. Before 1.0, breaking API changes take a minor version and compatible fixes a patch. A release is a PR that bumps the package versions, adds their `CHANGELOG.md` entries, and is titled `release <short>@<version>`, for example `release jest@0.2.1 vitest@0.1.0`. Merging it makes the Release workflow publish those versions with [release-it](https://github.com/release-it/release-it) over OIDC trusted publishing, as in other Laststance packages set up with [@laststance/npm-publish-tool](https://github.com/laststance/npm-publish-tool). Each package's npm trusted publisher must name `release.yml`; a new package needs a manual placeholder publish before one can be attached. See [docs/releasing.md](docs/releasing.md) for the steps, the [trusted publisher settings](docs/releasing.md#trusted-publishers) and the local fallback.

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community expectations.

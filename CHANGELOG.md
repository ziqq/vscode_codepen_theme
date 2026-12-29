# Changelog

## 1.0.7
- **FIXED**: Dart named record fields in `typedef` declarations use the purple member color

## 1.0.6
- **CHANGED**: use lossless Brotli compression for bundled WASM grammars, reducing the installed extension size by about 80% while preserving syntax highlighting

## 1.0.5
- **FIXED**: Swift local bindings, class members, and type references use their intended colors, including in files with `try await` conditions
- **FIXED**: Gradle Groovy DSL calls and properties use member colors, while local script variables use local colors

## 1.0.4
- **FIXED**: Dart operator return types use the same highlighting as other type annotations

## 1.0.3
- **FIXED**: fenced examples in documentation comments use a single muted foreground across languages with syntax refinement

## 1.0.2
- **FIXED**: Dart mixin fields and methods retain member colors in declarations and references, while local variables, parameters, and constants preserve their own roles
- **FIXED**: Dart extension-type representation fields are highlighted as members
- **FIXED**: Kotlin named and anonymous objects and companion objects preserve member colors and local binding scopes
- **FIXED**: PHP property declarations in traits and classes use the same member colors as property references
- **FIXED**: editor verification recognizes Rust attribute italics, publishes completion signals atomically, and avoids reading styles from disconnected editor nodes

## 1.0.1
- **ADDED**: automated deployment of the language screenshot gallery to GitHub Pages
- **FIXED**: GitHub Release titles contain only the release version

## 1.0.0
- **BREAKING_CHANGES**: removed every bundled language definition, TextMate grammar, language configuration, and snippet
- **ADDED**: `CodePen Theme Original Italics`, preserving the Original palette while retaining the full theme-owned italic layer; `CodePen Theme Original` keeps only the shared annotation/decorator italic exception
- **ADDED**: legacy Operator Mono Lig/Operator Mono typography with Monaco/Courier fallbacks for the editor, integrated terminal, Debug Console, and `[Log]`-scoped Output editor; editor ligatures are enabled
- **ADDED**: complete TypeScript and JavaScript React samples with real-provider scope, color, and contextual-refinement assertions; all refinement language IDs now have full samples
- **ADDED**: 35 complete fixtures for the remaining user-facing VS Code built-in grammars, bringing the provider contract to 68 samples and rejecting undeclared sample sources
- **ADDED**: optional, theme-scoped syntax refinement using bundled parsers, with a debounced worker, stale-result protection, and automatic removal when switching themes
- **ADDED**: independent contextual, incomplete-edit, lifecycle and actual-editor regression checks; parser license and packaged-asset integrity checks
- **ADDED**: full-source color assertions for the original 33 refinement-oriented samples, Makefile provider coverage, and multi-position Dart plus Java/Just/Make editor checks
- **ADDED**: semantic highlighting with JS/TS local/declaration distinctions and Dart member/constructor roles; keep Dart keyword typography separate from color rules
- **ADDED**: 30 recorded live CodePen variants, exact-span reference audits with explicit known differences, color checks for 30 language fixtures, and real JS/TS and optional Dart semantic verification
- **ADDED**: migration guidance and a curated list of language providers
- **ADDED**: syntax samples and CI validation for generated sources and VSIX contents
- **ADDED**: provider-version and representative TextMate scope compatibility contract
- **ADDED**: generated visual baseline and reviewed screenshot integrity checks
- **ADDED**: CI-only installation and real-provider tokenization checks for VS Code `1.96.0`, `1.105.1`, and `1.134.0`
- **ADDED**: real VS Code screenshot smoke tests for representative built-in and recommended providers
- **ADDED**: scheduled Marketplace provider-version and engine-drift monitoring
- **ADDED**: generated language-support provider compatibility table with version bands
- **ADDED**: release tag/package/changelog consistency guard
- **CHANGED**: provider-marked annotations, decorators, and Swift attributes use one yellow italic style across supported languages, with a gray `@` marker matching CodePen; unrelated at-sign syntax remains language-owned
- **CHANGED**: centralized theme variant metadata across generation, runtime gating, packaging, and validation; `package.json` is now the single typography-default source; removed invalid font-setting keys from generated color-theme JSON
- **CHANGED**: apply measured classic Twilight JS/TS roles across languages: neutral type references, blue bindings, purple members, and gray operators; preserve existing TextMate decorations
- **CHANGED**: keep bracket-pair rainbow colors from overriding syntax foregrounds and sort palette keys alphabetically
- **CHANGED**: the extension now contributes only the CodePen color theme
- **CHANGED**: the checked-in theme is generated from `src/colors.js` and `src/theme.js`
- **CHANGED**: the generated theme is minified before packaging
- **CHANGED**: syntax scopes for non-built-in formats are provided by recommended language extensions
- **CHANGED**: provider-agnostic TextMate defaults preserve colors across grammar updates
- **CHANGED**: minimum supported Visual Studio Code version is now `1.96.0`
- **CHANGED**: preview screenshots use optimized local WebP assets and VSIX size is limited
- **FIXED**: Dart constants remain blue in declarations and resolved references, including imported constants located through Dart-Code, while ordinary class fields and methods remain purple
- **FIXED**: macOS verification scripts locate the `Code` executable in newer VS Code versions while retaining support for `Electron`
- **FIXED**: Dart constant constructor declarations, super-formal parameters,
  and qualified enum members retain their declaration/member roles with and
  without semantic highlighting.
- **FIXED**: Dart's implicit enum `values` getter is highlighted as a member
  when referenced inside its enum declaration.
- **FIXED**: Dart named-argument values retain their binding color instead of inheriting the argument-label color
- **FIXED**: Dart switch-pattern bindings remain blue when referenced inside string interpolation
- **FIXED**: inline code and square-bracket references remain visible inside documentation comments across refinement providers
- **FIXED**: exact 1,885/1,885 classic Twilight foreground parity for the recorded JS/TS/JSX corpus, including old-parser contexts for `import type`, labelled/function/mapped types, assertion signatures, `satisfies`, and JSX expressions
- **FIXED**: runtime/type references and local bindings in JS/TS; Dart documentation, enums and callback types; Java bare fields/parameters; method/field roles across typed languages; Just aliases and Make separators
- **FIXED**: Swift/SCSS container color leakage, C format strings, Ruby/PHP/Kotlin interpolation, dotenv values, Sass hex values and Svelte directives
- **FIXED**: Java modifiers, array types, fields and record components, with blue static-final/interface constants and purple methods; Dart annotation colors; Just/Make targets and automatic Make variables
- **FIXED**: member, type, unit and interpolation colors in C/C++, C#, Go, PHP, Python, Rust, Swift, Sass/CSS and TOML; Rust attributes have gray markers and yellow italic names, Sass mixins and directives follow CodePen, and TOML table names are yellow with white brackets

## 0.12.1
- **ADDED**: `justfile` language support with Makefile-style syntax highlighting

## 0.12.0
- **ADDED**: `dsl` syntax highlighting support (CoCoNut DSL / C4 Model)

## 0.11.2
- **CHANGED**: `js` syntax highlighting for `ts` and `tsx` files
-
## 0.11.1
- **CHANGED**: `dart` syntax highlighting (comment block)

## 0.11.0
- **ADDED**: `env` syntax highlighting
- **ADDED**: `rust` syntax highlighting
- **ADDED**: `toml` syntax highlighting
- **ADDED**: `java` syntax highlighting
- **ADDED**: `go.mod` and `go.sum` syntaxes highlighting

## 0.10.3
- **CHANGED**: `yaml` syntax highlighting (comment block)

## 0.10.2
- **ADDED**: `gradle` syntax highlighting
- **FIXED**: `SASS` and `SCSS` syntax highlighting

## 0.10.1
- **CHANGED**: Package meta data

## 0.10.0
- **ADDED**: `SASS` and `SCSS` syntax highlighting

## 0.9.1
- **CHANGED**: `Python` syntax highlighting

## 0.9.0
- **ADDED**: `Python` syntax highlighting
- **ADDED**: `GO` syntax highlighting
- **CHANGED**: `JS` syntax highlighting
-
## 0.8.1
- **ADDED**: `makefile` syntax highlighting
-
## 0.8.0
- **ADDED**: `yaml` syntax highlighting

## 0.7.1
- **CHANGED**: Package meta info
- **CHANGED**: `Markdown` syntax highlighting

## 0.7.0
- **ADDED**: `SQL` syntax highlighting, [#2](https://github.com/ziqq/vscode_codepen_theme/issues/2)
- **CHANGED**: Base colors to origin from `codepen.io`
- **CHANGED**: Syntax highlighting for (`JSON`, `JS`, `CSS`, `HTML`, `DART`)

## 0.6.0 - 0.6.3
- **CHANGED**: `JavaScript` syntax highlighting

## 0.5.0
- **ADDED**: `Dart` syntax highlighting

## 0.4.0
- **ADDED**: `JSON` syntax highlighting

## 0.3.0
- **ADDED**: `JavaScript` syntax highlighting

## 0.2.0
- **ADDED**: `HTML` and `CSS` syntaxes highlighting

## 0.1.0
- **ADDED**: Stable release

## 0.0.1
- **ADDED**: Initial release

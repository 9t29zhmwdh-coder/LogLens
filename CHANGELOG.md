# Changelog, LogLens

All notable changes to this project will be documented in this file.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [1.3.14] - 2026-12-06

### Changed

Dependency and CI updates merged since v1.3.13, each with green checks:

- ci(dependabot): monatlich und gruppiert (#138)
- chore(ci): bump the actions group across 1 directory with 6 updates (#142)
- chore(deps): bump the npm group across 1 directory with 10 updates (#131)
- chore(deps): bump the cargo group with 6 updates (#139)
- chore(deps): bump notify from 8.2.0 to 9.0.0 (#140)
- chore(deps): bollard 0.21 auf 0.22 anheben (#143)

---

## [1.3.13] - 2026-12-05

### Fixed

The v1.3.12 tag produced no installers: a lockfile update moved the Tauri Rust crates to a newer minor than the npm packages, so the release build failed. This version restores the Tauri versions of the last published release and keeps the security updates.

### Changed

Dependency and CI updates merged since v1.3.12, each with green checks:

- fix(deps): Tauri-Versionen zwischen Rust und npm wieder angleichen (#136)

---

## [1.3.12] - 2026-12-05

### Changed

Dependency and CI updates merged since v1.3.11, each with green checks:

- security(deps): Lockfile auf kompatiblen Stand heben (Dependabot-Warnungen, cargo audit) (#134)

---

## [1.3.11] - 2026-10-12

### Changed

Dependency and CI updates merged since v1.3.10, each with green checks:

- chore(deps): bump the npm group across 1 directory with 3 updates (#115)
- chore(deps): bump the cargo group with 2 updates (#116)
- chore(ci): bump the actions group with 5 updates (#117)
- chore(deps): bump source-map-js from 1.2.1 to 1.2.2 in /frontend (#119)

---

## [1.3.10] - 2026-10-11

### Fixed

- The OpenSSF Scorecard badge in the README showed a broken image on GitHub. The live badge is fetched through GitHub's image proxy, which gives up after four seconds, and the Scorecard lookup behind it often takes longer. The badge is now a small image stored in `docs/badges/` with the score of the last release, so it always loads.

---

## [1.3.9] - 2026-09-30

### Changed

Dependency and CI updates merged since v1.3.8, each with green checks:

- chore(deps): bump recharts from 2.15.4 to 3.10.1 in /frontend (#87)

---

## [1.3.8] - 2026-09-30

### Changed

Dependency and CI updates merged since v1.3.7, each with green checks:

- chore(deps): bump dirs from 6.0.0 to 7.0.0 (#108)
- chore(deps): bump date-fns from 3.6.0 to 4.4.0 in /frontend (#86)

---

## [1.3.7] - 2026-09-30

### Changed

- Dependabot no longer raises minor and major updates of the Tauri stack, neither for the Rust crates (`tauri`, `tauri-*`) nor for the npm packages (`@tauri-apps/api`, `@tauri-apps/plugin-*`). The Tauri CLI refuses to build when a crate and its npm package differ in major or minor version, Dependabot raises the two sides in separate pull requests, and the regular CI never runs `tauri build`. A merged npm group could therefore leave the Rust side behind while every check stayed green, and only the release build failed. Patch updates still arrive on both sides. Minor and major updates of the Tauri stack are now made by hand, both sides in one change.

---

## [1.3.6] - 2026-09-30

### Changed

Dependency and CI updates merged since v1.3.5, each with green checks:

- chore(deps): bump vite from 8.3.0 to 8.3.1 in /frontend in the npm group (#107)

---

## [1.3.5] - 2026-09-30

### Changed

- **Own app icon.** Until now every tool in the portfolio carried the same RayStudio logo, byte for byte identical, so they could not be told apart in the Dock or in the title bar. LogLens now gets its own mark in the established house style: a round frame with a gold edge, a deep dark ground, the initials in a Didone serif and the golden ray with a sparkle across it.

  There are two versions, as Apple and Microsoft also keep it: from 128 points upwards the detailed one with the lettering, below that one without. Letterspaced capitals turn into a grey stripe at 32 points and only take space away from the initials.

  The colour values were read from `RegistrarCheck.png` rather than estimated: ground `#010d22`, gold from `#a7782f` through `#e2c47e` to `#ca9f4d`. The SVG sources live in `src-tauri/icons/source/`, so the mark can be changed later without rebuilding it.

---

## [1.3.4] - 2026-09-27

### Fixed

- The interface now starts in the system language (German on a German-language system, English otherwise) until you pick one with the language toggle. Before, it always started in English, whatever the system language. A stored value other than `en` or `de` no longer passes through unchecked.

---

## [1.3.3] - 2026-09-27

### Changed

Dependency and CI updates merged since v1.3.2, each with green checks:

- chore(ci): bump the actions group across 1 directory with 5 updates (#101)
- chore(deps): bump the npm group across 1 directory with 9 updates (#100)
- chore(deps): bump the cargo group across 1 directory with 7 updates (#103)

---

## [1.3.2] - 2026-09-25

### Security

- The app now runs with a Content Security Policy. Until now the configuration set none, so any script that found its way into the interface, for example through a crafted log line rendered somewhere unescaped, could have run with full access to the app's commands. The policy only allows the app's own scripts, styles and fonts plus the Tauri bridge, and blocks everything external.

### Fixed

- Every start fetched the JetBrains Mono font from Google Fonts, which told Google the address and start time of every machine running LogLens, although the privacy statement says no data leaves the device. The font now ships inside the app.

---

## [1.3.1] - 2026-09-25

### Fixed

- **Stable code signature on macOS.** The app was only signed by the linker, with an identifier generated per build instead of the bundle ID. macOS ties keychain access to that identity, so after every update the app could lose access to the credentials it stored and ask again. The bundle is now signed ad hoc as a whole (`signingIdentity "-"`), with the bundle ID as its identifier.

### Security

- rustls 0.23.45 (RUSTSEC-2026-0285, TLS 1.3 handshake messages accepted across encryption levels).

---

## [1.3.0] - 2026-08-27

### Added

- **Network log analysis.** A syslog listener as a new source type, plus a classification layer that reads what network equipment says instead of only showing the line. UniFi, pfSense, OPNsense and Mikrotik RouterOS are recognized; anything else that speaks syslog is still indexed and searchable.

  The syslog layer parses both wire formats and decides per line, not per source, because a site with mixed equipment sends RFC 5424 and RFC 3164 to the same port. Both parsers are tested against the examples printed in the RFCs themselves, including the year inference RFC 3164 needs because its timestamp carries no year: a December stamp read in January belongs to the previous year, while a device whose clock runs an hour fast must not be pushed back twelve months.

  The classification layer maps vendor wording onto shared event types. A wrong WiFi password reaches `wifi_auth_failure` whether it arrived as hostapd's `WPA: invalid MIC in msg 2/4` or as RouterOS's `rejected`, which is what lets the existing clustering group twelve failed handshakes from one device into one entry instead of twelve warnings. Extracted entities, the client MAC, the five-tuple, the interface, the firewall rule id, land in the entry's `fields`, so they are searchable through the existing FTS5 index with no schema change.

- **Azure OpenAI as an AI provider**, alongside Claude and Ollama. It authenticates with either a resource key or an Entra ID token, so a managed identity works without a long-lived secret. The endpoint is validated against `*.openai.azure.com` and `*.cognitiveservices.azure.com`: prompts carry log content, and a mistyped host would send it somewhere else. Error bodies from the service are not surfaced, because they can echo the prompt back.

- **`examples/send-demo-syslog.py`**, a generator that produces a synthetic network log stream for trying the listener out. Every address in it comes from the ranges RFC 5737 and RFC 3849 reserve for documentation, and the MAC addresses carry a real vendor prefix with an invented device half.

- The AI prompt now names the classified entities when an entry carries them, and asks for an answer from a network engineer rather than a software engineer. Without it the model sees only the vendor's phrasing, which is the least informative part of the line: hostapd says `invalid MIC in msg 2/4`, never `wrong WiFi password`.

### Fixed

- The RFC 3164 tag delimiter was a bare colon, which cut a leading MAC address in half. RouterOS opens its wireless lines with exactly that, so the client address was lost on every one of them. The delimiter is now a colon followed by a space, which is the actual convention.

- **The whole interface had lost its spacing.** A global `* { margin: 0; padding: 0 }` sat outside any cascade layer. Tailwind 4 puts its utilities into real layers, and an unlayered rule beats a layered one no matter the specificity, so every padding, margin and gap utility in the application was overridden. Cards had no borders or inner space, the search bar sat flush against its edges, everything ran together. Moving the reset into `@layer base` restores the layout the markup has described all along. This regressed with the Tailwind 4 upgrade in 1.2.x.

- **The time column showed "000" on every log line, since the first commit.** `toLocaleTimeString` with `fractionalSecondDigits` but without `hour`, `minute` and `second` formats only the fraction, so the call returned that literal string.

- **The clusters view was always empty.** `upsert_cluster` existed but nothing called it, so the grouper's work never left memory while the view reads the table. On top of that, the live update replaced the whole list with `top_errors(5)` on every incoming entry, which emptied the view again wherever the logs carry no errors. Clusters are now persisted as entries arrive, and the live update merges into the loaded list instead of replacing it, using the largest clusters rather than only the failing ones. The view is renamed from "Error clusters" to "Clusters" to match what it now shows.

- **Every cluster counted one occurrence too many.** `LogCluster::new` started the counter at one and the only caller incremented it immediately after, so the first entry was counted twice.

- The cluster list formatted its timestamps with a bare `toLocaleString()`, which follows the operating system rather than the language selected in the application. It now uses the same locale as the rest of the interface.

- The frontend's `LogSourceKind` named its variants in PascalCase while serde serializes them in snake_case. The type never matched what the backend sends. It was only ever passed to `JSON.stringify` for display, so nothing broke, but the declaration was wrong.

### Changed

- The conversion from a model's JSON reply into the analysis types moved out of the Claude provider into `ai/response`, shared by all three providers. It gained the tests it never had, and with them a fix: a confidence value is now clamped to 0.0 through 1.0, because a model asked for that range will occasionally answer 95, and the value goes straight into the interface.

---

## [1.2.3] - 2026-08-04

### Changed

- TypeScript 5.9.3 to 7. No source change was needed. The production build runs `tsc` ahead of vite, so the typecheck is not an optional extra here: it has to pass for anything to be produced at all. The generated files come out with the same content hashes as before.

---

## [1.2.2] - 2026-08-03

### Changed

- `thiserror` 1 to 2. The error strings the frontend shows are unchanged, held by new tests that pass under both versions. `cargo tree` confirms our code moved; 1.0.69 still appears below `tauri-build` through `json-patch`, which is not ours to raise.
- `dirs` 5 to 6. The directory the database lands in is unchanged, and CI checks that on macOS, Linux and Windows.
- `postcss` 8.5.24 to 8.5.25. The generated stylesheet keeps the same content hash.
- `github/codeql-action` 4.37.3 to 4.37.4 and `actions/attest` 4.2.0 to 4.2.1, merged separately and carried by this version. All pinned SHAs were checked against the tags their comments name.

### Added

- Tests that hold the `LlError` messages. These are not internal strings: `Serialize` hands the `Display` output straight to the frontend, where it appears in the window.
- A test that holds where the database directory resolves. If that derivation moves, the application looks for its data somewhere new and the old data is gone as far as a user is concerned.

### Removed

- `thiserror` from `ll-core` and `dirs` from `src-tauri`. Both were declared and never referenced.

---

## [1.2.1] - 2026-08-03

### Fixed

- Corrects a claim in the 1.2.0 entry. It said that leaving `rounded` in place would have halved every corner radius, because version 4 shifted the scale. That is wrong. Measured directly under Tailwind 4.3.3: `rounded` is still 0.25rem and is kept as an alias. The scale did shift, but under the name `rounded-sm`, which now means 0.25rem where it meant 0.125rem before. The dangerous case is source that already used `rounded-sm`, and this repository never did, so the rename changed nothing visually. The migration itself was correct; the reason given for it was not.

---

## [1.2.0] - 2026-08-03

### Changed

- Vite 6 to 8 and @vitejs/plugin-react 4 to 6. Vite 8 replaces the Rollup bundler with Rolldown. No configuration change was needed, and the output came out smaller: 620 kB of JavaScript instead of 641 kB, 11.7 kB of CSS instead of 13.1 kB.
- Tailwind CSS 3 to 4. The configuration file is gone. The custom colours and the mono font stack now live in the stylesheet as theme variables, and autoprefixer is no longer a dependency because version 4 handles prefixing itself.
- Two utility classes were renamed across five components. In version 3 `rounded` meant 0.25rem and `rounded-sm` meant half of that. Version 4 shifted the scale by one step, so the old `rounded` is now written `rounded-sm`. Keeping the old name would have quietly halved every corner radius in the interface. `outline-none` became `outline-hidden`.

### Fixed

- `.gitignore` now covers `*.db`. The database the pipeline builds to check the queries was sitting in the working directory unignored and could be committed by accident.

---

## [1.1.11] - 2026-08-02

### Added

- A smoke test in CI: the application is built, started, and checked to still be running five seconds later. Until now the pipeline only ever established that the code compiles. A program that builds cleanly and dies on launch would have passed every check and been discovered by whoever downloaded it.
- It runs on Linux and macOS. The Linux job needs `xvfb`, since a GTK window closes immediately without an X server, and that would produce a failure the runner invents rather than one the code has.
- The test also fails on a panic in the output even when the process survives, because a background task that dies quietly leaves the window open and useless.

---

## [1.1.10] - 2026-08-02

### Fixed

- **1.1.7 claimed a `bollard` upgrade that was never in it.** Its changelog describes moving to 0.21 and following the API reorganisation, but the merged pull request contained only `CHANGELOG.md`, `Cargo.toml` and `tauri.conf.json`. The version line in `crates/ll-core/Cargo.toml` and the migration in `docker_collector.rs` were missing, so the release shipped with `bollard` 0.18 and a changelog entry describing work that had not happened. The cause was mine: an intervening `git stash` removed the code changes from the working tree, and `git add -A` then committed what was left. This release contains what 1.1.7 said it did.
- The entry for 1.1.7 stays as written rather than being edited after the fact. It was published; correcting the record belongs here.

---

## [1.1.9] - 2026-08-02

### Changed

- React 18 to 19, together with `react-dom` and both type packages. Dependabot had split these across two pull requests, and neither could be merged alone: `@types/react-dom` 18 requires `@types/react` 18, so raising one of them left npm unable to resolve the peer dependency at all. Moving all four in one step resolves cleanly.
- The migration needed no code changes, which was checked rather than hoped for. `createRoot` was already in use, and the code contains no string refs, no `propTypes`, no argument-less `useRef`, no `forwardRef` and no `defaultProps`, which is the list of things React 19 removes. Callback refs, whose return value became a cleanup function in 19, do not appear either.

---

## [1.1.8] - 2026-08-02

### Fixed

- **File tailing has never worked on Windows.** `file_collector` only reacted to `Modify(Data(_))`, and Windows reports an append as `Modify(Any)`. Every appended line was therefore ignored there: no error, no message, just a window that stayed empty while the file grew. macOS and Linux send `Modify(Data(Content))`, which is why it went unnoticed. The filter accepts any `Modify` now. A surplus event costs nothing, because `read_new_lines` reads from the current position and returns immediately when there is nothing new; a missed one costs the entire feature.

### Added

- A test for the tailing loop, which had none, and a second that reports which event kinds the running platform actually sends. The second is what answered the question: guessing was not possible from a Mac, and the first attempt to reason about it reached the wrong conclusion, ruling the filter correct after checking only macOS.
- Both tests run on all three platforms. The tailing test fails on Windows without this fix, which is how the defect was established rather than assumed.

### Changed

- `notify` 6.1.1 to 8.2.0. Both versions behave identically on this point, verified by the measurement running under each: the platform decides the event kind, not the library version.
- The tailing test appends two lines rather than one, because `StacktraceAccumulator` holds a line back until the next one shows whether a continuation follows. That behaviour is now pinned.

---

## [1.1.7] - 2026-08-02

### Changed

- `bollard` 0.18.1 to 0.21.0, the Docker client. The options types moved out of the topic modules into `query_parameters` and lost their generic parameter, so `bollard::container::LogsOptions::<String>` becomes `bollard::query_parameters::LogsOptions`. `ListContainersOptions::filters` is optional now rather than a bare map.

---

## [1.1.6] - 2026-08-02

### Changed

- `sqlx` 0.8.6 to 0.9.0. The new version refuses to compile SQL that is not a `&'static str` unless the call is wrapped in `AssertSqlSafe`, which is how it forces dynamic statements to be looked at rather than waved through. That refusal is what surfaced the injection fixed in 1.1.4.
- The one dynamic statement carries that wrapper now, and the assertion is true: the string is assembled from fixed fragments only and every value arrives as a bound parameter. Before 1.1.4 the same wrapper would have been a false claim, which is why the upgrade waited for the fix rather than the other way round.
- The injection test from 1.1.4 passes unchanged under 0.9, so the guarantee survived the upgrade rather than being assumed to.

---

## [1.1.5] - 2026-08-02

### Security

- `keyring` switches from `crypto-openssl` to `crypto-rust`, which takes OpenSSL out of the Linux build. The Secret Service protocol encrypts the session between the application and the keyring daemon, and that encryption came from the OpenSSL C library, reaching this tree through `keyring` and `secret-service`. `crypto-rust` implements the same algorithms the specification prescribes, AES-CBC with SHA-2 and HKDF, from the RustCrypto crates. The wire format belongs to the specification rather than to either implementation, so an existing keyring stays readable.
- Afterwards `Cargo.lock` holds no `openssl` package at all, where it held one before. With it goes a C library with a long CVE history and the requirement to have its development headers present when building for Linux. macOS and Windows never compiled this path; both use their native keychain.

---

## [1.1.4] - 2026-08-01

### Security

- **A filter value from the frontend could rewrite the SQL query.** `structured_query` assembled its WHERE clause with `format!` and inserted `cluster_id` as a raw string between quotes. That value comes from `QueryFilter`, which the frontend fills, so an apostrophe in it escaped the literal and changed the condition. Passing `x' OR '1'='1` returned every row in the table instead of none. All values are now bound parameters and the SQL text is assembled from fixed fragments only.
- A test demonstrates it rather than asserting it: it fails against the previous code, where the crafted filter returns two rows instead of zero, and passes after the change. A second test covers the ordinary case so the fix cannot silently break normal filtering.
- Reachability, stated plainly: the frontend is this application's own code, so an attacker needs a way to influence what it sends. It is not remotely exploitable as shipped. It is still an injection in a tool whose subject is other people's log files, and the fix costs nothing.

### Fixed

- The changelog entry for 1.1.3 read "one declared dependencies ... They were" for a single item. Corrected.

---

## [1.1.3] - 2026-08-01

### Removed

- One declared dependency that no code references: `notify-debouncer-full`. It was compiled on every build, shipped its own transitive tree, counted toward the supply-chain surface, and produced a Dependabot pull request proposing an upgrade to code nobody calls. Verified by removing it and running `cargo check`, `cargo clippy` with `-D warnings` and the full test suite, all clean.

---

## [1.1.2] - 2026-08-01

### Changed

- `sha2` from 0.10 to 0.11. The new version returns a digest type that no longer implements `LowerHex`, so `format!("{:x}", ..)` stopped compiling. The hex string is now written a byte at a time. That detail matters more than it looks: the fingerprint it produces is stored in `log_clusters` in the user's database, and a different rendering would leave existing clusters pointing at nothing while new lines got fresh fingerprints, so grouping would quietly fall apart.
- A test pins the fingerprint of a fixed log line to the value measured under 0.10 before the upgrade, and a second checks the shape is lowercase hex of the expected width. Both were verified to fail when the formatting is altered, so they are evidence rather than decoration.

---

## [1.1.1] - 2026-08-01

### Changed

- Dependabot no longer retries the `glib` update it cannot perform. GHSA-wrw7-89jp-8q8g is fixed in 0.20, and this project cannot reach it: `tauri` 2.x pins `gtk ^0.18`, `gtk` 0.18 requires `glib ^0.18`, and no patched 0.18.x exists, so cargo rejects the upgrade rather than resolving it. Three attempts had already failed identically, each one a red run on `main` that carried no information. Only the unreachable versions are ignored, so a backported 0.18.x fix would still arrive, and the advisory itself stays visible in the Security tab. The block goes away when Tauri moves to gtk-rs 0.20, the condition already recorded in `SECURITY.md`.

---

## [1.1.0] - 2026-07-31

### Security

- **The default AI backend is now Ollama rather than Claude.** A fresh installation defaulted to the cloud backend, so the first explanation anyone requested sent their log lines off the machine unless they had found the setting first. Existing installations keep whatever they have stored. Requesting an explanation with Claude selected and no stored key already errored before sending, and still does.
- `SECURITY.md` claimed "no external network calls except localhost (Ollama)". That was untrue whenever the Claude backend was selected, which was the default. It now describes both backends and what each transmits.

### Added

- `SECURITY.md` records GHSA-wrw7-89jp-8q8g against `glib` 0.18.5, which cannot be fixed from this repository because Tauri 2.11.5 pins `gtk ^0.18` and no patched 0.18.x exists.

### Fixed

- The supported-versions table still listed `0.1.x`, a line that no longer exists.

---

## [1.0.10] - 2026-07-31

### Changed

- Both READMEs now open with the concrete problem clustering solves, which is a log filled with hundreds of identical stack traces from one retried request, rather than four feature nouns separated by dots. The exclusion paragraph draws the line against BugRadar explicitly: this is for a log you sit down with, BugRadar is the one that watches live.

---

## [1.0.9] - 2026-07-30

### Added

- `Cargo.lock` is committed. It was listed in `.gitignore`, so every build resolved dependencies afresh and no two builds were guaranteed to use the same versions. For an application rather than a library the lock file belongs in the repository: it is what makes a release reproducible and what lets a security advisory be checked against what actually shipped.

---

## [1.0.8] - 2026-07-30

### Changed

- The `Check` job runs on Linux, macOS and Windows instead of macOS alone. The release builds artifacts for all three, so a fault that only shows on one of the other two reached a release before anything noticed.
- The Linux leg installs the GTK and WebKit packages Tauri builds against. The runner ships neither, and without them `cargo check` fails at `gobject-2.0` before reaching any code. The release workflow already installed the same packages, which is why releases worked while no Linux check existed.
- `run_macos` in the system collector carries the same `#[allow(unused_variables, unused_mut, unreachable_code)]` its Windows counterpart already had. Both guard their body with a `cfg` block that returns early on other platforms, which leaves the rest unreachable and the parameters unused. Only the Windows function had the attribute, and with `-D warnings` the macOS one failed to compile on Linux and Windows. Nothing noticed while `Check` ran on macOS alone, where the dead path is never taken.
- The ruleset now requires `Check (ubuntu-latest)`, `Check (macos-latest)` and `Check (windows-latest)` in place of the single `Check`. A matrix renames the job, so leaving the old context required would have left a check that can never report again.

---

## [1.0.7] - 2026-07-29

### Added

- `frontend/src/vite-env.d.ts`, referencing `vite/client`. Vite has always declared modules for `*.css` and the other asset types it handles, but nothing in this project pulled that declaration in. TypeScript 5 accepts the untyped side-effect import of `index.css` regardless, so the gap stayed invisible; TypeScript 7 rejects it with `TS2882`. The file belongs to Vite's own project scaffold and was simply missing, so this closes an existing hole rather than preparing for a specific upgrade.
### Security

- The release workflow no longer grants `contents: write` for its whole run. The permission moves to the one job that publishes the release, and everything else runs with `contents: read`. OpenSSF Scorecard scores the Token-Permissions check 0 out of 10 whenever any workflow holds a top-level write permission, regardless of how little of the run needs it, so this single line was what held the check at zero.

---

## [1.0.6] - 2026-07-29

### Changed

Dependency and workflow updates merged since 1.0.5:

- chore(ci): bump the actions group across 1 directory with 3 updates
- chore(deps): bump autoprefixer

---

## [1.0.5] - 2026-07-28

### Fixed

- The CodeQL job requested `packages: read`, `actions: read` and `contents: read` at job level, repeating grants the workflow level already provides. OpenSSF Scorecard counts that as excessive token permissions and scores `Token-Permissions` at 0 out of 10 for it. The job now requests only `security-events: write`, which is the one grant that genuinely exceeds the workflow default.

## [1.0.4] - 2026-07-28

### Changed

- CodeQL moved from GitHub's default setup to an advanced setup with a committed `.github/workflows/codeql.yml`. The default setup skips pull requests that touch no code of a given language, so a dependency pull request changing only a lock file reported `skipping` on the required `Analyze (...)` checks forever and could never be merged. The workflow runs on every pull request regardless of what changed. It also uses the `security-extended` query suite, which the default setup does not allow choosing. Required checks are unchanged: verified on `BugRadar` that all eight, the generic `CodeQL` check included, turn green under this setup.
- Dependabot now groups only minor and patch updates per ecosystem; majors arrive as individual pull requests. The previous grouping put React 18 to 19, Tailwind 3 to 4 and similar breaking changes into one pull request together with urgently needed security patches, which made the whole batch unreviewable and unmergeable. Actions stay grouped wholesale. Follows `engineering-standards` v0.11.0.

## [1.0.3] - 2026-07-28

### Security

- `postcss` updated to 8.5.24, closing a high-severity path traversal in the source map auto-loading via `sourceMappingURL` that affects all versions up to and including 8.5.17.

Applied as a normal pull request rather than by merging Dependabot's, because Dependabot pull requests cannot currently pass this repository's required checks: CodeQL runs through GitHub's default setup, which does not trigger on a pull request that only touches a lock file, so its checks report `skipping` and never turn green. Bypassing a required check is not an option per `standards/ci-cd.md` section 7, so the fix takes the route that runs the full pipeline.

## [1.0.2] - 2026-07-28

### Added

- `.github/dependabot.yml`, covering GitHub Actions, the Cargo workspace and the frontend npm packages, with grouped weekly updates. The file was missing, and without it there are no version updates at all: security alerts only fire for disclosed vulnerabilities. Follows `engineering-standards` v0.10.0.

### Fixed

- `frontend/package.json` carried version 0.4.0 while the workspace and `tauri.conf.json` were on 1.0.1, the tagged version. All manifests now agree, so the next bump can touch every file that carries a version, as `release-process.md` section 2 requires.
- `actions/checkout` was pinned to two different SHAs across the workflows. All now use v7.0.1 with the full version in the comment.
- Seven actions were not pinned at all: `actions/checkout@v6`, `actions/setup-node@v6` in three places, `Swatinem/rust-cache@v2.9.1`, `tauri-apps/tauri-action@v1`, and `dtolnay/rust-toolchain@stable`, which is a branch and can be moved to point at different code at any time. All are now pinned to commit SHAs with the version in the comment, per `standards/ci-cd.md` section 2. Pinning also revealed that `Swatinem/rust-cache` was running on two different SHAs across workflows; both now use v2.9.1.
- Deliberately pinned at their current versions rather than upgraded. `actions/setup-node` would jump from v6 to v7, which is a major bump that belongs in its own reviewed PR. Dependabot, added in this same change, will now propose it.

## [1.0.1] - 2026-07-20

### Changed

- OpenSSF Scorecard workflow and badge.
- `copilot-instructions.md` for consistent AI-assisted contributions.
- Coverage reporting in CI (cargo-tarpaulin, with the sqlx database prepared and the coverage job's RUSTFLAGS relaxed so a Linux-only cfg warning doesn't fail the build).
- Unified the EN/DE language-switch link format.
- Split the README's security/CI badges onto their own line, separate from the platform/tech/AI badges (they were rendering as a single merged line).

## [1.0.0] - 2026-07-17

First stable release: a real, packaged, installable distribution exists
for end users. Real macOS/Windows/Linux installers (DMG, NSIS, AppImage/deb/rpm).

## [0.4.3] - 2026-07-17

### Changed
- CI: added an explicit `permissions: contents: read` block to the workflow(s) that were missing one (CodeQL `actions/missing-workflow-permissions`), narrowing the default GITHUB_TOKEN scope.

## [0.4.2] - 2026-07-17

### Security

- Bumped `vite` from `^5` to `^6` (`6.4.3`), which pulls in a patched
  `esbuild` (`^0.25.0`). Fixes 4 Dependabot alerts: esbuild dev-server
  CORS request forwarding, Vite `server.fs.deny` bypass on Windows,
  Vite path traversal in optimized-deps `.map` handling, and
  launch-editor NTLMv2 hash disclosure via UNC paths on Windows. All
  four only affect the dev server, not production builds. Verified
  `npm run build` still succeeds after the bump.

## [0.4.1] - 2026-07-17

### Changed

- README: added the missing Anthropic/Ollama line to Requirements,
  marked "(optional, for AI explain/root-cause; search, clustering and
  export work without either)".
- README.de: added the entire missing "Voraussetzungen" section (the
  German README had no requirements section at all), mirroring the
  English one.

## [0.4.0] - 2026-07-13

### Added

- Custom parser via regex template: define a named parser in Settings → Custom Parsers with a regex using named capture groups (`timestamp`, `level`, `service`, `message`, all optional), then assign it to a log source via the parser dropdown in Log Sources. A line that doesn't match falls back to auto-detection rather than being dropped. Closes the custom-parser blocker in this repo's Dual-Licensing Readiness assessment (ROADMAP.md); the multi-machine/fleet-aggregation blocker remains open by design.
- `LogSource.parser_hint` (persisted since the original schema, but never read anywhere) is now actually wired into `normalize_line`.

## [0.3.8] - 2026-07-12

### Fixed

- Removed em-dashes from ARCHITECTURE.md, CONTRIBUTING.md, and a source doc-comment in `crates/ll-core/src/models/log_entry.rs`. Swiss German orthography rule.
- Removed stale scaffold bookkeeping files `SKELETON.md` and `TEMPLATE_NOTES.md`.

## [0.3.7] - 2026-07-12

### Added

- TERMS_OF_SALE.md: terms covering the purchase of a pre-built, packaged distribution through a marketplace (as-is, no warranty, liability strictly capped at the amount paid). Does not modify the existing MIT LICENSE, which continues to cover the source code at no cost.

## [0.3.6] - 2026-07-11

### Fixed

- SemVer correction: v0.1.1 added a genuine new feature (full English/German UI translation, the app was previously English-only) but was versioned as a patch. Since a legitimate v0.2.0 minor (the cross-platform release workflow) already existed later in the history, the entire v0.2.x series was shifted to v0.3.x to make room: v0.1.1 through v0.1.3 became v0.2.0 through v0.2.2, and v0.2.0 through v0.2.5 became v0.3.0 through v0.3.5 (same commits, tags and releases recreated at identical SHAs), per the portfolio's SemVer discipline (patch = fix, minor = feature, major = finished product).

## [0.3.5] - 2026-07-11

### Added

- Documented Dual-Licensing readiness assessment in ROADMAP.md.

### Fixed

- Removed em-dashes from ROADMAP.md and SECURITY.md headings.

## [0.3.4] - 2026-07-11

### Fixed

- Updated actions/setup-node and tauri-apps/tauri-action to their latest major versions in CI and the release workflow, since GitHub is deprecating the Node.js 20 runtime and older action versions were being forced onto Node 24 and crashing during post-run cleanup.

## [0.3.3] - 2026-07-11

### Fixed

- Fixed the release workflow's stable-named DMG/installer/AppImage upload: it looked for the built bundle under `src-tauri/target/...`, but this is a Cargo workspace, so Cargo places build output under the workspace root `target/...`. The stable `LogLens.dmg`/`LogLens-Setup.exe`/`LogLens.AppImage` download links in README.md never actually got uploaded before this fix.

## [0.3.2] - 2026-07-11

### Fixed

- Corrected German README hero section: only the title image and title stay centered, tagline and badges are now left aligned like the English version

## [0.3.1] - 2026-07-10

### Fixed

- Removed em-dashes from README.md/README.de.md, replaced with colons

## [0.3.0] - 2026-07-10

### Added

- Release workflow: pushing a `v*` tag now builds macOS (DMG), Windows (NSIS installer) and Linux (deb + AppImage) bundles via `tauri-action` and attaches them to a GitHub Release. Not code-signed/notarized

## [0.2.2] - 2026-07-10

### Fixed

- `crates/ll-cli/Cargo.toml` had a hardcoded `version = "0.1.0"` instead of inheriting `version.workspace = true` like the other crates, causing it to drift out of sync with the workspace version

## [0.2.1] - 2026-07-10

### Changed

- Moved the "New here? -> beginners guide" callout in README.md above Overview (previously only appeared near Requirements)

### Added

- Added the "New here?" beginner guide callout to README.de.md (was missing)

## [0.2.0] - 2026-07-08

### Fixed

- App crashed on every launch: `.setup()` called `tokio::runtime::Handle::current()`,
  which panics ("there is no reactor running") since no ambient tokio runtime
  exists in that context. Switched to `tauri::async_runtime::block_on`/`spawn`,
  the correct Tauri v2 pattern
- `beforeDevCommand`/`beforeBuildCommand` in `tauri.conf.json` used `cd frontend`
  instead of `cd ../frontend`; `cargo tauri dev`/`build` failed for anyone
  following the README's Quick Start exactly as written
- Missing `thiserror` and `sqlx` dependencies in `src-tauri/Cargo.toml`; the app
  crate failed to compile at all. Promoted `sqlx` to a workspace dependency
  shared with `ll-core`
- A local `Result<T>` alias was shadowing `std::result::Result` in the
  `Serialize` impl for `LlError`
- Missing `src-tauri/capabilities/` permissions were blocking the event system
- Icons referenced in `tauri.conf.json` did not exist in the repo
- Unused `tauri-plugin-shell` dependency (registered but never invoked)
- Unused `AppState.log_tx` field and an unnecessary `mut` binding (clippy)
- `@import` for the Google Font came after `@tailwind` directives in `index.css`,
  which is invalid CSS order
- Missing `ES2021.Intl` lib entry in `tsconfig.json` broke the TypeScript build
  (`fractionalSecondDigits` was unrecognized); no frontend CI job existed to
  catch this before
- CI excluded the `loglens-tauri` crate from all checks, hiding all of the above
- README claimed the AI backend was Ollama-only; the app actually supports both
  Claude (default) and Ollama. Corrected badges, feature descriptions and
  architecture notes in both READMEs

### Added

- Full English/German UI translation (the app was previously English-only
  with no language toggle)
- README onboarding sections: how it runs, screenshot, in practice, uninstall/cleanup

## [0.1.0] - 2026-06-12

### Added

- Real-time log file monitoring using `notify` (cross-platform)
- Docker container log streaming via `bollard`
- Log parsers: JSON (tracing/slog/Winston), plaintext, nginx access/error
- SHA2 fingerprint-based error clustering (strips variable tokens)
- Similarity grouping via `strsim` edit distance for related patterns
- AI root-cause reports per cluster via Ollama (`localhost:11434`)
- SQLite FTS5 full-text search over normalised log entries
- Tauri v2 desktop shell with React/TypeScript frontend
- Search view with level and time-range filters
- Cluster view with occurrence counts and trend sparklines
- AI report panel per cluster
- Source configuration UI (log files + Docker targets)
- Bilingual README (English / German)
- CONTRIBUTING.md with development setup guide

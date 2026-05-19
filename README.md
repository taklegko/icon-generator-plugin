# Icon Generator

Codex plugin for creating icon assets for iOS, macOS, Android, and websites.

The plugin provides one skill, `icon-generator`, plus a Python CLI. The intended Codex workflow is:

1. Detect the current project type.
2. For edits, inspect and extract the current active icon first.
3. Create an immutable icon run with imagegen jobs.
4. Record the selected original imagegen output.
5. Normalize the approved master to `1024x1024` and run QA.
6. Create an apply plan, approve that exact plan, then apply.
7. Verify the active icon after apply and show only the applied preview returned by `apply`.
8. Validate, build/inspect resources, and diagnose macOS runtime icon issues when needed.

For macOS 26 / Liquid Glass icons, the plugin supports an Icon Composer `.icon` flow through `icon-composer-mcp`.

## Install For Local Development

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[test]"
```

## CLI

```bash
python -m app_icon_generator.cli detect --root . --json
python -m app_icon_generator.cli active-icon --root . --json
python -m app_icon_generator.cli extract-current-master --root . --out ~/Library/Caches/icon-generator/current-active-master.png --json
python -m app_icon_generator.cli inspect-xcode --root . --json
python -m app_icon_generator.cli icon-generator-doctor --json

python -m app_icon_generator.cli prepare-icon-run --root . --description "black comma icon" --json
python -m app_icon_generator.cli prepare-icon-run --root . --description "make the blue dot glow brighter" --from-current --json
python -m app_icon_generator.cli approve-edit-brief --run-dir <run> --approval-note "Edit brief approved." --json
python -m app_icon_generator.cli icon-job-status --run-dir ~/Library/Caches/icon-generator/runs/<run> --json
python -m app_icon_generator.cli record-imagegen-result --run-dir <run> --job-id variant-1 --source "$CODEX_HOME/generated_images/.../ig_*.png" --json
python -m app_icon_generator.cli label-icon-variant --run-dir <run> --job-id variant-1 --label matches-brief --note "Preserved elements look unchanged." --json
python -m app_icon_generator.cli finalize-icon-run --run-dir <run> --job-id variant-1 --json
python -m app_icon_generator.cli plan-apply --run-dir <run> --platform auto --mode auto --json
python -m app_icon_generator.cli plan-apply --run-dir <run> --platform web --json
python -m app_icon_generator.cli approve-apply --run-dir <run> --apply-plan <run>/apply-plan.json --approval-note "Design and apply plan approved." --json
python -m app_icon_generator.cli apply --approval <approval path returned by approve-apply> --json
python -m app_icon_generator.cli verify-applied-icon --approval <approval path returned by approve-apply> --json

python -m app_icon_generator.cli icon-composer-doctor --json
python -m app_icon_generator.cli icon-composer-install-guide --json
python -m app_icon_generator.cli wait-icon-composer-ready --timeout 300 --interval 5 --json
python -m app_icon_generator.cli inspect-built-app --app build/Build/Products/Debug/MyApp.app --json
python -m app_icon_generator.cli diagnose-macos-icon --root . --app build/Build/Products/Debug/MyApp.app --json
python -m app_icon_generator.cli find-running-apps --bundle-id com.example.MyApp --json
python -m app_icon_generator.cli validate --root . --json
```

Run artifacts are stored outside the repo by default under `~/Library/Caches/icon-generator/runs/` on macOS. Set `ICON_GENERATOR_CACHE_DIR` to override this for tests or playground runs. The plugin must not create variant/contact-sheet/source folders inside the app project.

Direct write commands such as `generate-apple`, `generate-android`, `generate-icon-composer`, and `sync-runtime-icons` are disabled in v0.7.0. Use `prepare-icon-run -> record-imagegen-result -> finalize-icon-run -> plan-apply -> approve-apply -> apply` so writes are tied to a specific source digest and apply plan digest.

For website favicons, use the same strict run workflow and select `--platform web` in `plan-apply`. Web apply writes `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png`, `android-chrome-192x192.png`, `android-chrome-512x512.png`, and `site.webmanifest` into the site's web public directory. It returns the HTML `<link>` snippet but does not edit HTML templates automatically.

For "edit the current app icon" tasks, use `active-icon` and `extract-current-master` or `prepare-icon-run --from-current`. `active-icon` returns `sourceOptions` with the authoritative `active-current` icon only. The plugin ignores `.icon-generator-backups/`, legacy `.app-icon-generator-backups/`, build output, and `IconSource/` when determining the active icon. `IconSource/` files are reported separately as history/reference candidates, not as default edit sources.

For current active app icon edits, `plan-apply --platform auto` selects the active platform only. It does not add website favicons just because the repo also has a web target. Use `--platform web` explicitly when the requested output is favicon assets.

For current-icon edits, `prepare-icon-run --from-current` creates an `editBrief` and blocks imagegen jobs until `approve-edit-brief` is called. The agent must show the brief first: requested changes, preserved elements, intensity, target area, style constraints, and forbidden changes. After generation, each completed variant must be labeled `matches-brief`, `minor-drift`, or `violates-preserved-elements` before `finalize-icon-run`. A violating variant can be finalized only with `--allow-brief-violation` after explicit user override.

For targeted current-icon edits, `prepare-icon-run --from-current` defaults to one fast variant. The agent should ask whether to make `1` quick conservative variant or `4` variants for comparison before image generation; use `--variants 4` only when the user wants a choice set. New icon designs still default to four variants.

Visual tasks are approval-gated. A request like "make the blue dot glow brighter" means create and show a preview, not write platform assets. Do not run `approve-apply` or `apply` until the user approves both the immutable preview and the read-only apply plan.

Visual edits such as glow, shadow, black/white background cleanup, glossy material changes, or tiny artifact removal should use image generation/editing to produce a clean master preview. The plugin workflow intentionally rejects deterministic geometry/edge repairs for these cases so agents do not apply threshold masks, median filters, blur patches, row/column interpolation, or other low-level pixel retouching to production icons.

Run artifacts, QA sheets, crops, masks, previews, and diagnostics live in the run directory outside the project by default. Do not write temporary artifacts to `App/Resources/IconSource`; leave a final master in project resources only when explicitly requested.

`finalize-icon-run` normalizes the selected master to `1024x1024`. Oversized square images are resized down. Non-square or undersized sources fail unless the user explicitly approves crop or upscale flags.

Legacy Apple apply writes a clean `AppIcon.appiconset`. If stale iOS files are found during macOS generation, or stale macOS files are found during iOS generation, they are backed up and removed.

If a macOS app overrides its icon at runtime, for example with `NSApplication.shared.applicationIconImage`, `validate`, `diagnose-macos-icon`, and `plan-apply` report the Swift file and any extra icon PNG resources. Runtime resources like `NotificationIcon.png` are synchronized only when they are explicitly included in the approved apply plan.

During the run workflow, backups are written to `<run-dir>/backups/`, outside the project. A backup is a safety copy of the previous active files before overwrite; it does not affect the active icon and is not used as a source. Legacy `.icon-generator-backups/` and `.app-icon-generator-backups/` folders are ignored as history.

After `apply`, the result includes `postApplyVerification`, `appliedPreviewPath`, `appliedPreviewSourcePath`, and `previewManifestPath`. `appliedPreviewPath` is an immutable copy under the run `qa/` directory with a unique timestamped filename; show that file in chat, not the mutable project PNG. Use `verify-applied-icon` to re-check later; it creates a fresh immutable display preview every time. For macOS, the verification output includes rebuild/relaunch/cache guidance because Xcode compiles asset catalogs into the built `.app`, and Dock/Finder/LaunchServices can keep showing stale bundle icons until the app is rebuilt and relaunched.

`approve-apply` writes both a content-addressed approval file such as `approvals/apply-17d4fa72644d.json` and a stable `approvals/apply-approval.json`. Automation should use the exact path returned by `approve-apply`; the stable path exists for scripts that need a fixed filename.

## Icon Composer

The plugin declares the `icon-composer` MCP server:

```json
{
  "mcpServers": {
    "icon-composer": {
      "command": "npx",
      "args": ["-y", "icon-composer-mcp"]
    }
  }
}
```

Run the local preflight before using `.icon` output:

```bash
python -m app_icon_generator.cli icon-composer-doctor --json
```

macOS 26 Liquid Glass rendering needs Icon Composer / `ictool`, either installed directly or bundled with Xcode 26. Node.js 18+ and `npx` are useful for `icon-composer-mcp`, but they do not block `.icon` output when local `ictool` is ready.

For macOS targets with `MACOSX_DEPLOYMENT_TARGET >= 26.0`, `plan-apply --mode auto` prefers Icon Composer when `ictool` is available. If Icon Composer is missing, auto returns a blocked plan with `requiresUserDecision=true`, no write actions, install commands, and legacy fallback options. `approve-apply` rejects blocked plans. Use `icon-composer-install-guide`, let the user install Icon Composer manually, then run `wait-icon-composer-ready` and re-plan.

If the user refuses to install Icon Composer, rerun `plan-apply --mode legacy-appiconset` only after that explicit choice. Legacy mode creates flat PNG assets and will not produce macOS 26 Liquid Glass `.icon` output.

Icon Composer apply writes `AppIcon.icon` as a project resource outside `Assets.xcassets`, removes the same-name legacy `AppIcon.appiconset` after backing it up, and updates `project.pbxproj` so the `.icon` is copied through the target Resources build phase. The generated `icon.json` uses `position.scale = 1` for a full-composition foreground PNG. Post-apply verification also checks Xcode navigator cleanliness: there must be one canonical `PBXFileReference` with `path = AppIcon.icon` and `lastKnownFileType = folder.iconcomposer.icon`, with no duplicate root-relative `App/Resources/AppIcon.icon` reference.

After Icon Composer apply, build the app and inspect the compiled icon:

```bash
xcodebuild -scheme MyApp -project MyApp.xcodeproj -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
python -m app_icon_generator.cli inspect-built-app --app build/Build/Products/Debug/MyApp.app --json
```

## Local Playground

The repository includes a no-marketplace playground that runs against disposable copies of the fixture projects:

```bash
bash playground/run_playground.sh
```

Generated playground output is written to `playground/.work/` and ignored by git.

## Scope

V1 supports iOS, macOS, Android app icons, website favicons, and macOS Icon Composer `.icon` output. It writes image assets and icon metadata. In Icon Composer mode it may also update `project.pbxproj` to add the approved `.icon` resource to the target Resources build phase. It does not edit app manifests, HTML templates, Flutter package configuration, React Native configuration, runtime icon code, App Store screenshots, Play Store screenshots, Windows assets, watchOS, or tvOS assets unless a future version explicitly adds that behavior.

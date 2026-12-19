# Xcode Skills

Xcode 27 ships a set of Agent Skills written by Apple for its coding agent integration. This repository is a snapshot of those skills, exported with `xcrun agent skills export`. Each tag name shows the Xcode version the snapshot came from.

> [!WARNING]
> I keep this repository for my own use, so the recommended way to get these skills is to export them from your own Xcode. You can still install them from here at your own risk. I make no promises about safety or maintenance, and these copies may not match your version of Xcode.

## Skills

| Skill | What it covers |
| --- | --- |
| `adopt-c-bounds-safety` | The C `-fbounds-safety` language extension: pointer annotations, adoption, build settings, and runtime debugging. |
| `app-intents-specialist` | App Intents best practices for the execution model, entities and queries, parameters, donation, and localization. |
| `app-intents-whats-new-27` | App Intents APIs new in iOS 26 and iOS 27, including intent modes, interactive snippets, and Spotlight indexing. |
| `app-resizability` | Making layouts work in resizable windows and multiple windows by replacing legacy shared-state APIs. |
| `audit-xcode-security-settings` | Auditing and enabling security build settings, from compiler warnings and static analyzer checkers to Enhanced Security. |
| `building-document-based-swiftui-applications` | Building document-based SwiftUI apps with the new `Document` protocol, and migrating existing ones. |
| `device-interaction` | Checking app behavior on a device or simulator through screenshots, the UI hierarchy, and touch input. |
| `foundation-models-specialist` | Using Apple's language models from Swift with `FoundationModels`, including `LanguageModelSession`, prompting, `@Generable` structured output, tool calling, and on-device versus server models. |
| `macos-touch-gestures` | Adding and fixing direct touch support in macOS apps alongside mouse input, covering `NSGestureRecognizer`, hover, long press, drags, and multitouch. |
| `modernize-tests` | Migrating XCTest and XCUIAutomation suites to Swift Testing, or adopting newer Swift Testing patterns. |
| `siri-app-integration` | Integrating an app with Siri's model with `@AppIntent(.tool)`, `@AppEntity(.generable)`, entity properties, `Skills.skillsbundle`, and `sirimetadataanalyzer`. |
| `siri-evaluations` | Writing, running, and analyzing `SiriEvaluations` tests to measure how Siri chooses and fills in an app's App Intents and diagnose failing scenarios. |
| `swiftui-specialist` | SwiftUI best practices for data flow, environment, `ForEach` identity, animation, localization, and soft-deprecated APIs. |
| `swiftui-whats-new-27` | SwiftUI APIs new in the 2027 releases, such as the `@State` macro, reorderable containers, and toolbar changes. |
| `xctrace` | Profiling, performance analysis, and hang triage with `xctrace`, Apple's command-line interface to Instruments, including capturing and reading `.trace` and `.atrc` files. |

## Export your own skills (recommended)

You need Xcode 27 or later. This command exports every skill Xcode provides into `./xcode-skills`, one folder per skill:

```bash
xcrun agent skills export
```

Pass `--output-dir` to export somewhere else. After you update Xcode, export again with `--replace-existing` so the new versions overwrite the old ones:

```bash
xcrun agent skills export --replace-existing --output-dir ~/xcode-skills
```

`xcrun` runs the tool from the Xcode selected with `xcode-select`. If you have more than one Xcode installed, set `DEVELOPER_DIR` to export from a specific one:

```bash
DEVELOPER_DIR=/Applications/Xcode-beta.app/Contents/Developer xcrun agent skills export
```

To install your export, give either CLI the local path instead of this repository:

```bash
npx skills add ./xcode-skills -g
```

```bash
gh skill install ./xcode-skills --from-local --all --agent claude-code --scope user
```

## Install from this repository

This is at your own risk (see the warning at the top). Each skill is a folder at the repository root, and both CLIs detect them there.

### With npx skills

The [`skills`](https://github.com/vercel-labs/skills) CLI needs Node.js. Without more arguments, it asks which skills and agents you want:

```bash
npx skills add tatsuz0u/xcode-skills
```

`--list` shows the available skills without installing anything:

```bash
npx skills add tatsuz0u/xcode-skills --list
```

This installs one skill for Claude Code at the user level, so it works in every project:

```bash
npx skills add tatsuz0u/xcode-skills --skill swiftui-specialist -g -a claude-code
```

And this installs every skill:

```bash
npx skills add tatsuz0u/xcode-skills --skill '*'
```

Without `-g`, skills go into the current project. Use `npx skills remove` to uninstall them.

### With gh skill

`gh skill` is part of the GitHub CLI and is still in preview, so its flags may change. Run it with only the repository to choose skills and an agent interactively:

```bash
gh skill install tatsuz0u/xcode-skills
```

`gh skill preview` prints a skill so you can read it before installing:

```bash
gh skill preview tatsuz0u/xcode-skills swiftui-specialist
```

This installs one skill for Claude Code at the user level:

```bash
gh skill install tatsuz0u/xcode-skills swiftui-specialist --agent claude-code --scope user
```

`--all` installs every skill:

```bash
gh skill install tatsuz0u/xcode-skills --all --agent claude-code --scope user
```

The default scope is `project`. When `gh` runs non-interactively, the default agent is GitHub Copilot, so pass `--agent` for any other agent.

## Credits

Apple wrote and published the content of these skills, and this repository holds it as Xcode exports it, without edits. All rights to it belong to Apple. This repository is not affiliated with or endorsed by Apple.

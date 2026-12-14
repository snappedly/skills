# Contributing to Snappedly Skills

Snappedly Skills is open source under the [MIT License](LICENSE). Contributions are welcome.

By submitting a contribution, you agree that it is licensed under the MIT License and that you have the right to license it on those terms.

Everyone who takes part in this project follows the [Code of Conduct](CODE_OF_CONDUCT.md).

Ask questions and discuss ideas in [Discussions](https://github.com/snappedly/skills/discussions). Report bugs and request features with the issue forms.

## Before opening a pull request

1. Keep each skill at `skills/<group>/<name>/SKILL.md`.
2. Keep the `name` frontmatter value aligned with the skill directory, and list each skill in the README. In a README table, write each hyphen in a skill name as a non-breaking hyphen (U+2011), so GitHub keeps the name on one line.
3. Follow the [Agent Skills specification](https://agentskills.io/specification) for frontmatter. This repository also allows two Claude Code extensions that the specification does not define: `disable-model-invocation` and `argument-hint`.
4. Add or update `agents/openai.yaml` when the skill's invocation metadata changes.
5. Keep supporting Markdown files local to the skill package.
6. Give each skill `license: MIT` frontmatter and a `LICENSE.txt` file. `npx skills add` copies only the skill folder, so the file must carry every copyright notice that applies to the skill. When a skill adapts another project's work, add that project's notice to the skill's `LICENSE.txt` and to [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
7. Update the README or changelog when a user-facing workflow changes. When setup changes required repository configuration, explain the migration for existing repositories and update the setup skill's repeat-run path.
8. Install the validation dependencies, then run the validation check. The check needs Python 3.12 or later.

   ```bash
   python -m pip install -r requirements-validation.txt
   python scripts/validate-skills.py
   ```

## What validation checks

- Frontmatter uses only the specification's fields and the two extensions above. A `name` is at most 64 lowercase letters, digits, and single hyphens. A `description` is at most 1,024 characters and contains no `<` or `>`.
- Each skill has an `agents/openai.yaml` file with a `display_name` and a `short_description` of 25 to 64 characters, the length Codex expects. Its `allow_implicit_invocation` value is the opposite of `disable-model-invocation`. Every `agents/openai.yaml` file belongs to a skill package with a `SKILL.md` file.
- Each skill has `license: MIT` frontmatter and a `LICENSE.txt` file with the Snappedly copyright notice.
- Local links, images, reference definitions, and `href` or `src` attributes resolve to files inside the skill package.
- The README names every skill, and each skill name in a README table uses non-breaking hyphens.
- Each shared block listed in `SHARED_BLOCKS` in `scripts/validate-skills.py` appears exactly once in each file listed for it, between `<!-- shared: name -->` and `<!-- /shared: name -->` lines, and every copy is identical. Skills install as separate folders, so text that two skills share, such as the `prepare-delivery` steps in `deploy` and `submit`, is copied into each skill. Validation fails on a missing, duplicated, or differing copy, a malformed or unmatched marker, and a block `SHARED_BLOCKS` does not list. Edit one copy, then paste it over the others. To share new text, wrap each copy in markers and add the block to `SHARED_BLOCKS`.
- `changelog.json` lists releases newest first, and each entry follows the rules in [Releases](#releases).

## Refresh the Web Interface Guidelines pin

`skills/background/code-review/GUIDELINES.md` holds a copy of the Vercel Web Interface Guidelines, pinned to one upstream commit. Installed skills never fetch the guidelines, so an upstream rule change reaches users only through a release. To refresh the pin:

1. Find the latest upstream commit that changed `command.md`:

   ```bash
   gh api 'repos/vercel-labs/web-interface-guidelines/commits?path=command.md&per_page=1' --jq '.[0].sha'
   ```

2. Download `command.md` at that commit:

   ```bash
   curl -fsSL "https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/<sha>/command.md"
   ```

3. Replace the text below the horizontal rule in `GUIDELINES.md` with the downloaded text. Remove its slash-command frontmatter and its `$ARGUMENTS` line, and keep the rest of the upstream wording.
4. Update the commit and the retrieval date at the top of `GUIDELINES.md`.
5. Read the diff before you commit. The `code-review` Interface axis follows `GUIDELINES.md`, so a maintainer decides on anything other than an interface rule before it ships. List the changed rules in the changelog.

## Pull requests

Changes reach `main` through a pull request, and validation must pass before it can merge. Describe the user-facing change, the skills affected, and the validation you ran. Keep unrelated workflow changes in separate pull requests. If a change alters invocation behavior, explain the intended implicit or explicit invocation policy in the pull request description.

## Releases

Release preparation should update [CHANGELOG.md](CHANGELOG.md) and [changelog.json](changelog.json), pass validation, and use a semantic version tag with a leading `v`. A breaking change requires a major-version increment.

`changelog.json` holds the customer-facing notes for the [Skills changelog on docs.snappedly.com](https://docs.snappedly.com/changelog/?product=skills). For each release, add an entry with these fields:

- `version`: the release version without the leading `v`, such as `1.0.0`.
- `title`: a Title Case summary of the release.
- `changes`: one or more objects, each with a `type` and a `summary`. The type is `feature`, `improvement`, `fix`, `security`, or `deprecation`. The summary describes the resulting behavior in plain text.

Write skill names in Title Case, such as Codebase Cleanup. Leave out links, PR numbers, attribution, and code formatting. Validation rejects links and attribution. It also fails when the newest release in `CHANGELOG.md` has no entry in `changelog.json`.

The docs site reads `changelog.json` from `main`. It shows an entry only after the matching `v<version>` GitHub release is published, and it dates the entry from that release. Draft releases and prereleases stay hidden. No website change or deployment is needed. To correct published wording, edit the entry on `main`.

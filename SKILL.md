---
name: conventional-commits
description: "Use this skill to generate conventional commit messages. Trigger on: 'write a commit message', 'commit message for', 'git commit', 'what should I commit', 'generate commit', or whenever the user describes changes they made and needs a properly formatted commit. Follows the Conventional Commits spec (feat, fix, chore, docs, refactor, test, style, ci, perf, build). Works from a description, a diff, a file list, or a mix. Do NOT use for general git operations like branching, merging, or rebasing."
---

# Conventional Commits

Generates commit messages following the Conventional Commits 1.0.0 spec.

## Format

\`\`\`
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
\`\`\`

## Types

| Type       | When to use                                              |
|------------|----------------------------------------------------------|
| \`feat\`     | New feature for the user                                 |
| \`fix\`      | Bug fix for the user                                     |
| \`docs\`     | Documentation only                                       |
| \`style\`    | Formatting, no logic change                              |
| \`refactor\` | Code restructuring without feature/fix                   |
| \`perf\`     | Performance improvement                                  |
| \`test\`     | Adding or fixing tests                                   |
| \`chore\`    | Build process, dependencies, tooling                     |
| \`ci\`       | CI/CD config changes                                     |
| \`build\`    | Changes affecting the build system                       |
| \`revert\`   | Reverts a previous commit                                |

Breaking changes: append \`!\` after the type/scope, add \`BREAKING CHANGE:\` in the footer.

## Workflow

1. Identify the input (description, diff, file list, or mix)
2. Infer type and scope
3. Write subject line: imperative, lowercase, no period, under 72 chars
4. Add body if the why/how isn't obvious
5. Add footer for breaking changes or issue refs
6. Output in a code block; offer 2-3 variants if ambiguous

## Examples

Input: "added JWT refresh token logic in the auth service"
\`\`\`
feat(auth): add JWT refresh token support
\`\`\`

Input: "fixed a crash when the user list was empty"
\`\`\`
fix(users): prevent crash on empty user list
\`\`\`

Input: "rewrote the DB connection pool, not backward compatible"
\`\`\`
refactor(db)!: replace connection pool implementation

BREAKING CHANGE: pool config options have been renamed and restructured.
\`\`\`

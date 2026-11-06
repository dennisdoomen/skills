# Skills

Agent skills for C# and .NET development, code reviews and clean git history, packaged as the `dennisdoomen-skills` plugin for Claude Code and GitHub Copilot CLI.

| Skill | Description |
|---|---|
| [`coding-guidelines`](skills/coding-guidelines/SKILL.md) | Coding and unit testing guidelines for C# and .NET, with review checklists and test naming examples |
| [`http-api-guidelines`](skills/http-api-guidelines/SKILL.md) | Guidelines for designing, documenting and versioning HTTP APIs |
| [`code-review`](skills/code-review/SKILL.md) | A step-by-step review of a PR or branch on GitHub or Azure DevOps, against the guidelines and Ponytail |
| [`check-rework`](skills/check-rework/SKILL.md) | Verify that every review comment on a PR was addressed properly |
| [`address-review-comments`](skills/address-review-comments/SKILL.md) | Fix review comments on your own PR, fold the fixes into the right commits, reply and resolve |
| [`create-commits-and-pr`](skills/create-commits-and-pr/SKILL.md) | Restructure branch history into clean commits and write a PR description |
| [`restructure-pr-commits`](skills/restructure-pr-commits/SKILL.md) | Restructure the commits on an existing PR into focused, reviewable commits |
| [`fixup-commits`](skills/fixup-commits/SKILL.md) | Fold changes into an earlier commit with a fixup commit and an autosquash rebase |
| [`plain-english`](skills/plain-english/SKILL.md) | Write clear English for PR descriptions, commit messages and review comments |

The plugin depends on two plugins that are installed from their own marketplaces:

- [Ponytail](https://github.com/DietrichGebert/ponytail): `ponytail`, `ponytail-review`, `ponytail-audit` and more
- [C# Coding Guidelines](https://github.com/dennisdoomen/CSharpGuidelines): `csharp-guidelines`

The testing guidelines recommend [FluentAssertions](https://fluentassertions.com), [FakeItEasy](https://fakeiteasy.github.io) and [Mockly](https://github.com/dennisdoomen/mockly).

## Install

### Claude Code

```bash
claude plugin marketplace add DietrichGebert/ponytail
claude plugin marketplace add dennisdoomen/CSharpGuidelines
claude plugin marketplace add dennisdoomen/skills
claude plugin install dennisdoomen-skills@dennisdoomen-skills
```

Installing `dennisdoomen-skills` also installs `ponytail` and `csharp-guidelines`. Skills appear as `/dennisdoomen-skills:<skill>`.

### GitHub Copilot CLI

Copilot CLI does not install plugin dependencies, so install Ponytail and the C# guidelines yourself:

```bash
copilot plugin marketplace add DietrichGebert/ponytail
copilot plugin install ponytail@ponytail
copilot plugin marketplace add dennisdoomen/CSharpGuidelines
copilot plugin install csharp-guidelines@csharp-guidelines
copilot plugin marketplace add dennisdoomen/skills
copilot plugin install dennisdoomen-skills@dennisdoomen-skills
```

## Adding your team's rules

The code review loads a team skill with extra guidelines when one is installed, such as `<team>-coding-guidelines`. If that skill has a `references/checklists.md`, the review walks its blocks right after the general checklist. Use IDs with a prefix of your own (for example `TA1`) so they do not clash with the general ones.

## Contributing

1. Create `skills/<skill-name>/SKILL.md` with YAML front matter containing `name` and a `description` that says when to use the skill.
2. Put supporting documents in a `references/` subfolder and link to them from `SKILL.md`.
3. Check the plugin with `claude plugin validate .`.
4. Open a pull request.

## License

[MIT](LICENSE)

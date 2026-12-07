# GitHub issue templates

Free GitHub issue forms and a pull request template you can drop into any repository: a bug report form, a feature request form, a `config.yml` that turns off blank issues, and a pull request template.

Click **Use this template** to start a new repository with them, or copy the `.github` folder into an existing one. They take effect on the default branch.

```
.github/
├── ISSUE_TEMPLATE/
│   ├── bug_report.yml        # issue form: what happened, steps, version, OS, logs
│   ├── feature_request.yml   # issue form: the problem first, then today's workaround
│   └── config.yml            # no blank issues, plus a contact link
└── pull_request_template.md
```

| File | What it asks for |
| --- | --- |
| [bug_report.yml](.github/ISSUE_TEMPLATE/bug_report.yml) | What happened, steps to reproduce, version (required), operating system, logs rendered as code, and a "searched existing issues" check |
| [feature_request.yml](.github/ISSUE_TEMPLATE/feature_request.yml) | The problem and who has it, what people do today instead, an optional proposed solution, and how much it would help |
| [config.yml](.github/ISSUE_TEMPLATE/config.yml) | Turns off blank issues and adds a contact link. Point it at your Discussions or help page |
| [pull_request_template.md](.github/pull_request_template.md) | What changed, why, the linked issue, how it was tested, screenshots for UI changes |

## Tips

- **Ask only what a maintainer needs to act.** Every required field makes the form longer; long forms get skipped or filled with junk.
- **Ask for the problem before the solution.** The workaround people use today tells you more than the button they suggest.
- **Check the YAML.** One bad indent hides the whole form. Open the file on GitHub to see any error.
- **Create the labels first.** Labels named in a template are only applied if they exist in the repository.

A longer walkthrough with a Markdown version and the five issue form field types is at [roadmarq.ai/github-issue-template](https://roadmarq.ai/github-issue-template/).

## Feedback from people who are not on GitHub

These templates come from [Roadmarq](https://roadmarq.ai), a feedback board by Dutify. Customers can post feature requests and bug reports and vote, with or without an account, and the board comes with a roadmap and a changelog. You don't need Roadmarq to use the templates.

## License

MIT. Use them for anything, including commercial work.

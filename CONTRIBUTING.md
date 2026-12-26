# Contributing

These rules apply to every Patine Initiative repository that has no `CONTRIBUTING.md` of its own. Contributions are welcome, but there is no commitment to maintenance: a pull request may take long or go unanswered. Every project is under 0BSD, so a fork is always an option and needs no permission.

## Clean room

Don't contribute code to a project after reading the source of the software it reimplements, headers included, or a port of it to another language. Reading manuals, standards and published documentation is fine, and so is running the original and observing what it does.

Whoever has read the source can still help: report a bug, or describe a difference in behavior by the input and the output of each program. Never paste or describe the original's code, in an issue, a pull request or a comment.

**Why:** a translation inherits the license of what it translates. One contribution based on the original's code is enough to put the project's license in doubt.

## License

Contributions are released under the license of the repository. Submit only what may be released that way: original work, with no code, tests or documentation taken from the original.

## AI tools

Code is judged by its result, not by who or what wrote it. Whoever opens the pull request answers for it, clean room included. Agents follow the repository's `AGENTS.md` and never open, close, approve or merge a pull request.

## Pull requests

- Keep each one to a single concern. For a large change, open an issue first.
- Follow the [conventions](https://github.com/felipe-coletti/conventions) for code, names and commits.
- Cover changes in behavior with a test, compared with the original where possible.
- State in the description:
  - where the behavior comes from: the document, or what was observed by running the original;
  - that the original's source was not consulted;
  - what was not checked.

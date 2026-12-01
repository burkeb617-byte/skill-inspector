# Skill Inspector

An AI agent skill for reviewing third-party skills before installation. It combines NVIDIA SkillSpector scan findings with an assistant's review of the underlying source.

Maintained by Brayden Burke.

## What it does

- Reviews the exact version or artifact being considered for installation.
- Checks instructions, scripts, dependencies, MCP configuration, and generated content.
- Examines file access, network requests, credentials, shell commands, persistence, and prompt injection.
- Produces an `APPROVE`, `CAUTION`, or `REJECT` recommendation with supporting evidence.
- Uses manual source review when SkillSpector is unavailable and states the missing scan coverage.

The skill instructions are in [SKILL.md](SKILL.md).

## Use the skill

Download this repository and provide the repository folder to an AI assistant that supports agent skills. Follow your assistant's skill installation workflow.

Ask the assistant to review a local skill directory or a repository at a specific commit or release. For example,

> Use Skill Inspector to review this local skill folder before I install it.

For a repository review, include the repository URL and the exact tag or commit you plan to install.

The assistant needs read access to the target source. When the `skillspector` command is available, the workflow also runs its static scan with `--no-llm`. SkillSpector installation and requirements are documented in the [upstream project](https://github.com/NVIDIA/SkillSpector).

## Review limits

Findings apply to the reviewed files and version. Automated scans and source review can miss vulnerabilities or behavior that appears at runtime. The report records incomplete coverage and uncertainty.

## Attribution

NVIDIA maintains the [SkillSpector scanner](https://github.com/NVIDIA/SkillSpector). This repository contains Brayden Burke's assistant instructions for using scan evidence and reviewing source. Install the scanner separately from its upstream project.

## License

The skill instructions and documentation in this repository are available under the [MIT License](LICENSE). SkillSpector is distributed separately under its own license.


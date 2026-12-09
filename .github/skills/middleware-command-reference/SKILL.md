---
name: middleware-command-reference
description: "Use when creating or updating a practical command reference, troubleshooting cheat sheet, or operational runbook for STP middleware using official documentation."
argument-hint: "Middleware, version, environment, and operational task"
---

# Middleware Command Reference

Create concise, practical English command notes for the STP technical support squad. Follow the workspace middleware command-note instructions.

## Workflow

1. Identify the requested product and operational task. Check existing workspace notes for the product version, operating system, shell, deployment model, and relevant conventions. Ask for the product if it is unclear; ask for other missing details when they materially affect correctness or safety. Otherwise state assumptions explicitly.
2. Locate and consult the product's official documentation, preferably for the deployed version. Verify each command, subcommand, option, and version-specific behavior against relevant official pages. If the version is unknown, identify the documentation version used and flag compatibility as unverified. If official documentation cannot be accessed or a command cannot be verified, say so and do not present it as verified.
3. Select useful commands for the requested task and environment. Prioritize read-only health, status, and diagnostic commands; include state-changing or recovery commands only when relevant. Do not invent paths, endpoints, service names, options, or outputs.
4. Write or update a Markdown note in the relevant middleware folder, preserving existing conventions and content. For each command, include its purpose, shell and prerequisites where relevant, a fenced code example using clearly named placeholders, and an expected result or verification step. Group commands by operational task.
5. For potentially disruptive commands, explain impact, prerequisites, confirmation checks, and recovery or rollback where applicable. Do not include real credentials, tokens, private keys, or sensitive account and trade data. Do not run commands against an environment or change its state without explicit user authorization.
6. Link the relevant official documentation pages near the commands or in a references section. Clearly distinguish illustrative output from observed output, and identify any unverified details or limitations.

If the user requests an answer in chat instead of a file, provide the same practical command list and source links in the response.
---
description: "Use when writing or updating STP infrastructure and middleware command notes, troubleshooting guides, or operational runbooks."
applyTo: "**/*.md"
---

# Middleware Command Notes

- Write concise, practical notes in English for the STP technical support squad. Place notes in the relevant middleware folder and follow existing local conventions when present.
- Organize commands by operational task, such as health checks, diagnostics, configuration, or recovery. Explain when to use each command and its expected result.
- Use fenced code blocks with the appropriate shell or language. State the operating system, shell, execution location, required permissions, and version dependencies when relevant.
- Replace environment-specific values with clearly named placeholders. Never include real credentials, tokens, private keys, or sensitive account and trade data.
- Prefer read-only checks first. For commands that change state or may disrupt service, clearly describe the impact, prerequisites, confirmation checks, and recovery or rollback steps where applicable.
- Include a practical verification command or expected output when possible. Distinguish example output from observed output.
- Refer to the official documentation for the relevant product and version when verifying commands, options, and behavior. Include links to the relevant official pages in the notes.
- Do not invent flags, paths, service names, endpoints, or version-specific behavior. Check available workspace context, and mark details that cannot be verified explicitly.
- Do not execute commands against an environment or change its state without explicit user authorization.
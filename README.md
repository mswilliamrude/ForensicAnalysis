# Forensic Analysis Project

This repository contains a collection of advanced forensic and security methodologies derived from real-world security assessments and incident response engagements. The focus is on complex, obfuscated, and monolithic architectures.

## Overview

The methodologies documented here provide actionable strategies for security researchers, penetration testers, and forensic analysts dealing with heavily protected or poorly understood applications. The core document, `new_SKILLS.md` (and integrated into the `abstract-forensic-methodologies` skill), outlines approaches for:

- **Dynamic Analysis & Deobfuscation:** Bypassing tools like PyArmor via runtime instrumentation (e.g., GDB, LD_PRELOAD).
- **Exploitation:** Discovering Local Privilege Escalation (LPE) paths in self-extracting binaries via Shared-Object hijacking.
- **Architecture Review:** Analyzing cryptographic escrow mechanisms and identifying topological configurations in monolithic deployments.
- **Code Reconstruction:** Utilizing heuristics and AI assistance to recover source code when standard decompilers fail.
- **Reporting & Archival:** Standardized approaches for capturing analytical inquiries, generating comprehensive security assessments, and securely archiving tamper-evident artifacts using hash-derived encryption keys.

## Integration & Automation

This project is designed to integrate seamlessly with AI-assisted development and analysis environments. By providing these methodologies as structured "skills", AI agents can contextually apply these techniques when requested.

### Integration with Opencode

Opencode can directly utilize the knowledge base within this repository via its "skills" system. 

1. **Skill Location:** The core methodologies are stored in `.opencode/skills/abstract-forensic-methodologies/SKILL.md`.
2. **Usage:** When interacting with Opencode, requests involving "forensic methodologies", "PyArmor bypassing", "dynamic instrumentation", or "security assessment generation" will trigger the agent to load this skill.
3. **Application:** Opencode can then guide you through applying these specific methodologies (e.g., setting up GDB hooks, analyzing extraction paths, structuring a final report) based on the instructions defined in the skill document.

### Integration with Claude / Anthropic

When using Claude (via API, web interface, or an integrated agent system like Opencode), you can provide the methodologies as system prompts or context files.

- **System Context:** You can paste the contents of the methodology documents into Claude's system prompt to give it specialized knowledge for a forensic analysis session.
- **Task Guidance:** By providing the methodologies, Claude can structure its analytical steps, ensuring it follows the recommended heuristic code reconstruction or artifact archival processes.

### Integration with Visual Studio / VS Code

While these methodologies are conceptual, they heavily influence how you interact with tools within your IDE.

1. **Documentation Reference:** Keep the methodology markdown files open as a reference guide while performing analysis.
2. **AI Copilots (e.g., GitHub Copilot, Cline/RooCode):** If you are using an AI assistant within VS Code, ensuring this repository's structure and the `SKILL.md` files are accessible in your workspace allows the assistant to read and apply these methodologies to the codebase or binaries you are analyzing.
3. **Task Automation:** The reporting and archival methodologies (e.g., the bash commands for secure archival) can be integrated into VS Code Tasks (`tasks.json`) for quick execution.

## Getting Started

1. Clone the repository.
2. Review the core methodologies in `new_SKILLS.md` or `.opencode/skills/abstract-forensic-methodologies/SKILL.md`.
3. Ensure your AI agent (like Opencode) is configured to load the skills from the `.opencode/skills/` directory.

## Maintenance

The master document for the abstract methodologies should be maintained in `.opencode/skills/abstract-forensic-methodologies/SKILL.md` to ensure AI agents have access to the latest updates.
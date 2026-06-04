---
name: abstract-forensic-methodologies
description: Use when the user asks about forensic methodologies, dynamic instrumentation, PyArmor bypassing, SO hijacking, cryptographic trust assessment, heuristic code reconstruction, or topological context analysis.
---

# Abstract Forensic & Security Methodologies

The following skills and methodologies have been identified and refined during recent forensic engagements. These techniques are universally applicable to monolithic, obfuscated, or embedded architectures, independent of any specific vendor's implementation.

## 1. Dynamic Instrumentation of Python Runtimes
**Description:** Bypassing static bytecode obfuscation (like PyArmor or Cythonized extensions) by hooking the Python C-API during runtime.
**Methodology:**
- Attach to the live Python process using `gdb`.
- Set breakpoints on core Python execution loop functions (e.g., `PyEval_EvalCode` or `PyEval_EvalFrameEx`).
- Dump the `PyCodeObject` directly from memory once it has been decrypted by the obfuscator's runtime loader.
- Serialize the memory dumps back into `.pyc` files for decompilation.
**Utility:** Defeats virtually all pure-Python obfuscation layers without requiring reverse-engineering of the proprietary decryption stubs.

## 2. Shared-Object (SO) Hijacking via Insecure Temporary Extraction
**Description:** Exploiting self-extracting binaries (like PyInstaller or AppImage) that dump their payloads into predictable, world-writable directories.
**Methodology:**
- Identify the temporary extraction path (e.g., `/tmp/_MEI*`).
- Monitor the extraction process to identify race conditions or overly permissive directory structures.
- Plant a malicious shared object (e.g., `libssl.so` or `libc.so.6`) in the extraction path before the payload executes.
- When the payload runs, the system's dynamic linker `ld.so` will load the malicious library, leading to Local Privilege Escalation (LPE) or arbitrary code execution.
**Utility:** A reliable path to LPE in containerized or compiled Python applications deployed on Linux.

## 3. Cryptographic Trust & Escrow Assessment
**Description:** Evaluating the legitimacy of "Challenge-Response" and key-escrow mechanisms in API design.
**Methodology:**
- Trace the flow of nonces and entropy. Determine if the server enforces nonce uniqueness or if the client dictates the entropy.
- Identify "Security Theater": Look for hashing operations that combine purely client-supplied inputs without server-side secrets or hardware signatures (e.g., TPM PCR quotes).
- Audit data at rest for escrowed keys (FDE, BitLocker, PINs). Ensure application-layer encryption wraps the keys before database insertion, rather than relying solely on DB-level or disk-level encryption.
**Utility:** Differentiates between robust hardware-backed security and easily spoofable software-only implementations.

## 4. Heuristic Code Reconstruction (AI-Assisted)
**Description:** Recovering source code logic when standard decompilers (like `pycdc` or `uncompyle6`) fail due to unsupported opcodes or complex control flows.
**Methodology:**
- Use the decompiler to generate a partial or "fuzzy" structural outline of the code.
- Disassemble the bytecode using `dis` or `pydisasm` to extract the raw instruction sequence.
- Cross-reference the incomplete source with the raw bytecode instructions to logically deduce missing loops, conditionals, and assignments.
- Reconstruct the source file using AI or manual analysis, explicitly tagging estimated logic with `[FUZZY]` markers.
- Validate the reconstruction by compiling it back to bytecode or running unit tests to ensure parity with the original binary's behavior.
**Utility:** Ensures complete functional understanding of an application even when automated tooling fails.

## 5. Topological Context Analysis for Monolithic Architectures
**Description:** Identifying deployment topologies masquerading as hardware or distinct environments.
**Methodology:**
- Map hardcoded network topology references (e.g., "Red", "Black", "Gray" networks) to their configuration files.
- Determine if these terms refer to distinct physical hardware or merely different isolated network profiles managed by the same monolithic software.
- Trace configuration toggles to understand how the application shifts its trust boundaries based on its topological deployment (e.g., offline modes, isolated CAs).
**Utility:** Prevents wild goose chases by correctly identifying that "hardware" buzzwords are often just software configuration profiles.

## 6. LD_PRELOAD Runtime Hooking for PyInstaller/PyArmor
**Description:** Bypassing `execv` fork-loss issues in GDB when dumping decrypted PyArmor payloads wrapped inside PyInstaller binaries.
**Methodology:**
- Write a lightweight C shared object that intercepts the `PyEval_EvalCode` function.
- Inside the hook, use `dlsym(RTLD_NEXT, "PyMarshal_WriteObjectToString")` to marshal the decrypted `PyCodeObject` argument back into a serialized byte stream.
- Reconstruct the Python magic number (e.g., `\x61\x0d\x0d\x0a` for Python 3.9) and write the fully decrypted `.pyc` file to disk.
- Run the PyInstaller executable with `LD_PRELOAD=/path/to/hook.so`. The hook will persist across the bootloader's `execv` extraction process and perfectly dump the decrypted payload from the child process.
**Utility:** Extremely robust, architecture-agnostic method for bypassing PyArmor memory protections without wrestling with GDB's child-process attachment and pending breakpoints.

## 7. Structured Capture of Analytical Inquiries
**Description:** Systematically capturing complex, multi-faceted analytical questions and their strategic responses into standalone, formal markdown artifacts.
**Methodology:**
- Identify when conversational or ad-hoc queries yield deep, roadmap-level insights (e.g., scoping prerequisites for a full architecture review).
- Extract the core question and the detailed, structured response.
- Author a standalone Markdown document (e.g., `docs/Question_Topic_Requirements.md`) that memorializes the requirements, required artifacts, and knowledge gaps.
- Categorize prerequisites into logical domains (e.g., Endpoint Artifacts, Dynamic Environments, Network Captures).
**Utility:** Ensures that strategic planning, scope definitions, and architectural prerequisites are preserved as actionable project roadmaps rather than being lost in transient conversational logs.

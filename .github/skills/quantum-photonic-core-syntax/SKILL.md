---
name: quantum-photonic-core-syntax
description: Repository-specific guidance for the manual QDK syntax-only consumer of quantum-photonic-core-syntax. Use when changing or reviewing this repository's validation workflow, upstream reference, or documentation.
---

# Quantum Photonic Core Syntax Consumer

Use this skill in `photon-atom-bot/quantum-photonic-core-syntax`, the npm package `@alexandrepedrosaai/quantum-photonic-core-syntax`. The README describes this repository as a standalone consumer of the owner's reusable validator suite. It identifies `WINDOWS-AI-QUANTUM-AGENT/HARDWERE/PHOTONIC/Photonic.Core.qs` as the upstream file and pins commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`.

## Triggers

Apply this guidance when changing or reviewing the consumer workflow, its source/commit reference, or documentation about what its check validates.

## Workflow

1. Read the README and the relevant existing workflow file before proposing changes. Confirm the documented manual trigger, upstream path and pin, and the actual workflow configuration; do not infer details from the repository name.
2. Keep the consumer's purpose narrow: the documented check is intended to load/compile Q# syntactically with QDK in an isolated project. Preserve syntax-only semantics and manual invocation unless the user explicitly requests a scope change.
3. Treat `@main` as provisional: the README says it is temporary until the suite owner publishes a version with 15 IDs. Do not present it as a stable release or change/pin it based on guesswork.
4. Make the smallest relevant edit. Do not add APIs, runtime behavior, quantum-result claims, hardware checks, or performance assumptions that are not established by repository documentation or workflow configuration.

## Scope and safety

- A successful syntax check is not execution of the Q# operations, proof of quantum results, or validation against Azure Quantum, a QPU, or other hardware. Say so explicitly when relevant.
- For syntax-only consumers, keep verification syntax/static; do not imply runtime or hardware validation.
- For benchmark or performance requests, avoid expensive or hardware-affecting workloads unless the user explicitly asks for them. First establish from repository evidence whether a benchmark exists; do not invent a benchmark command.
- The README says the modules still need to pass Actions after publication of the updated suite. Do not claim that this repository's check has passed or that suite publication occurred unless you verify that evidence.

## Safe verification and reporting

Inspect the diff and validate only the changed static artifacts using checks supported by the repository (for example, workflow/YAML syntax checks when available). Check the workflow's documented trigger and references without dispatching it by default. Do not run quantum operations, hardware jobs, or expensive performance workloads as routine verification. If an exact safe check is not documented, inspect the configuration and report that limitation rather than inventing a command or test result.

In the handoff, identify the files reviewed or changed, the static checks actually run and their results, and the evidence supporting any claims. Separate verified facts from README intent, and state unverified dependencies or limitations, including pending suite publication or Actions validation where applicable.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.

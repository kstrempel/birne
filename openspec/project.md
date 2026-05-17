# Project Context

## Purpose
A CLI utility designed to facilitate seamless interaction with various LLM providers, both local (e.g., Ollama) and remote. It allows users to send prompts directly from the terminal, enabling rapid prototyping of prompts and integration into shell-based automation workflows.

## Tech Stack
- **Language:** Rust
- **Build System:** Cargo
- **CLI Framework:** `clap` (for command-line argument parsing)
- **Planned Dependencies:**
  - `rig` (for LLM orchestration and interaction with Ollama)
  - `serde` / `serde_json` (for handling JSON requests and responses)

## Project Conventions

### Code Style
- **Formatting:** Standard `rustfmt`.
- **Linting:** Strict `clippy` usage to ensure high-quality, idiomatic Rust code.
- **Naming:** Follow standard Rust naming conventions (snake_case for functions/variables, PascalCase for structs/enums).

### Architecture Patterns
- **Command Pattern:** Using `clap`'s derive API to implement a clear, command-driven interface (e.g., `birne prompt`, `birne chat`, `birne list`).
- **Separation of Concerns:** Decoupling the CLI interface logic from the underlying `rig` provider logic to allow for easier testing and potential future expansion (like supporting other providers).

### Testing Strategy
- **Unit Testing:** Testing core logic like prompt construction and response parsing.
- **Integration Testing:** Testing the end-to-end flow with a mocked Ollama API server to ensure correct HTTP handling and error states.

### Git Workflow
- **Branching:** Feature-based branching (create a branch for each new capability).
- **Commits:** Conventional Commits (e.g., `feat:`, `fix:`, `docs:`, `refactor:`).

## Domain Context
This project resides in the space of "Local-First AI," focusing on privacy-preserving, low-latency, and developer-centric LLM interaction.

## Important Constraints
- **Performance:** Minimal startup latency to ensure it feels snappy in a terminal environment.
- **Efficiency:** Low memory and CPU footprint when idling.
- **Error Handling:** Robust handling of Ollama service unavailability or model loading errors.

## External Dependencies
- **LLM Providers:** Supports various providers via `rig`, including local instances like Ollama and remote APIs (e.g., OpenAI, Anthropic).

# CLAUDE.md - AI Assistant Guide

## Project Overview

This is a **Codespaces Rust Starter** template - a generic starter template for Rust developers to use in GitHub Codespaces and local Docker containers. It provides a pre-configured development environment with common Rust tools and VS Code extensions.

**License:** MIT

## Codebase Structure

```
/
├── .devcontainer/          # VS Code remote container configuration
│   ├── Dockerfile          # Ubuntu 18.04 base image with Rust toolchain
│   ├── devcontainer.json   # VS Code container settings and extensions
│   └── setup.sh            # Installation script for Rust tools
├── src/
│   └── main.rs             # Main Rust source file (entry point)
├── Cargo.toml              # Rust project manifest (edition 2018)
├── README.md               # Project documentation
├── CODE_OF_CONDUCT.md      # Contributor Covenant Code of Conduct
├── LICENSE                 # MIT license
└── .gitignore              # Ignores /target directory
```

## Development Environment

### Container Setup
- **Base Image:** Ubuntu 18.04
- **Rust Toolchain:** Installed via rustup (stable + nightly)
- **Shell:** zsh with oh-my-zsh

### Pre-installed Tools
- **System:** curl, git, gnupg2, jq, sudo, zsh, vim, build-essential, openssl
- **Rust:** rustup, rustfmt, clippy, cargo-expand, cargo-edit

### VS Code Extensions
- `matklad.rust-analyzer` - Rust language server
- `vadimcn.vscode-lldb` - LLDB debugger
- `serayuzgur.crates` - Cargo dependency management
- `ms-vsliveshare.vsliveshare` - Live Share collaboration
- `cschleiden.vscode-github-actions` - GitHub Actions support

## Build and Run Commands

```bash
# Build the project
cargo build

# Build with optimizations
cargo build --release

# Run the project
cargo run

# Check code without building
cargo check

# Format code
cargo fmt

# Run clippy linter
cargo clippy

# Run tests (when added)
cargo test
```

## Code Conventions

### Rust Edition
- **Edition 2018** - Uses modern Rust idioms and features

### Formatting
- **rustfmt** is configured for automatic formatting
- VS Code is set to format on save
- Run `cargo fmt` manually to format all code

### Linting
- **Clippy** is available for both stable and nightly toolchains
- Run `cargo clippy` to check for common issues and improvements

### Project Naming
- Package name: `rust-codespaces`
- Binaries output to `target/debug/` or `target/release/`

## Key Files

| File | Purpose |
|------|---------|
| `src/main.rs` | Main application entry point |
| `Cargo.toml` | Project dependencies and metadata |
| `.devcontainer/Dockerfile` | Container image definition |
| `.devcontainer/devcontainer.json` | VS Code container configuration |
| `.devcontainer/setup.sh` | Tool installation script |

## Testing

No test infrastructure is currently configured. To add tests:

```rust
// In src/main.rs or a separate module
#[cfg(test)]
mod tests {
    #[test]
    fn test_example() {
        assert_eq!(2 + 2, 4);
    }
}
```

Run tests with `cargo test`.

## Dependencies

Currently no external dependencies are declared in `Cargo.toml`. Add dependencies with:

```bash
cargo add <crate-name>
```

Or manually edit the `[dependencies]` section in `Cargo.toml`.

## AI Assistant Guidelines

### When Making Changes
1. Always run `cargo check` after code changes to verify compilation
2. Use `cargo fmt` to maintain consistent formatting
3. Run `cargo clippy` to catch common issues
4. Keep changes minimal and focused on the request

### Adding New Features
1. Add dependencies to `Cargo.toml` when needed
2. Follow Rust 2018 edition idioms
3. Use proper error handling with `Result` types for fallible operations
4. Document public APIs with `///` doc comments

### Container Modifications
- Edit `.devcontainer/Dockerfile` for system-level changes
- Edit `.devcontainer/setup.sh` for additional Rust tools
- Edit `.devcontainer/devcontainer.json` for VS Code settings/extensions

### Common Patterns
- Entry point is `fn main()` in `src/main.rs`
- Build artifacts go to `/target` (gitignored)
- Use `println!()` for standard output
- Use `eprintln!()` for error output

## Git Workflow

- Main development happens on feature branches
- Conventional commit messages are recommended (e.g., `feat:`, `fix:`, `docs:`)
- The `/target` directory is gitignored

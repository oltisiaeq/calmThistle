# calmThistle

![CI](https://img.shields.io/github/actions/workflow/status/oltisiaeq/calmThistle/ci.yml?branch=main&label=CI) ![Rust](https://img.shields.io/badge/rust-1.70+-DEA584) ![License](https://img.shields.io/github/license/oltisiaeq/calmThistle?color=blue) ![Version](https://img.shields.io/badge/version-0.7.1-green)

calmThistle is a Rust command-line tool for high-throughput text transformation. It reads files, trims whitespace, adds line numbers, and writes formatted output. Powered by Clap for argument parsing, Rayon for parallelism, and Serde for structured config. Includes unit tests and assert_cmd integration tests.

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Running Tests](#running-tests)
- [Contributing](#contributing)
- [Changelog](#changelog)
- [License](#license)

## Features

- Single static binary with no runtime dependencies
- Rayon-powered parallel line processing for large files
- Clap derive macros for ergonomic CLI arguments (--input, --output, --verbose)
- Stdin support: `cat file.txt | calmThistle --output -`
- 100% safe Rust -- no unsafe blocks
- Integration tests with assert_cmd and predicates

## Prerequisites

- Rust 1.70 or higher (stable toolchain)
- Cargo (included with Rust)

## Installation

```bash
cargo install calmThistle
# or from source
git clone https://github.com/oltisiaeq/calmThistle.git
cd calmThistle && cargo build --release
```

## Usage

```bash
# Process a file with default settings
calmThistle --input file.txt --output result.txt

# With verbose output and line numbering
calmThistle -v --input file.txt
# => Processed 42 lines
# => Done in 1.23ms

# Process from stdin
cat file.txt | calmThistle --output -
```

## Project Structure

```
calmThistle/
├── src/main.rs
├── tests/integration_test.rs
├── Cargo.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
cargo test
# with output
cargo test -- --nocapture
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 kenji tanaka.

## Acknowledgements

- Built with Rust, Clap, Rayon, and Serde
- CI/CD powered by [GitHub Actions](https://github.com/features/actions)
- Badges by [shields.io](https://shields.io)
- Inspired by best practices from the open-source community

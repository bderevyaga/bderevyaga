<div align="center">

# Bogdan's Developer Playground

**A hands-on collection of programming examples, experiments and technical notes.**

[Languages](#programming-languages) · [HTTP servers](#http-servers) · [Embedded systems](#embedded-systems) · [Diagrams](#diagrams) · [Docker](#getting-started-with-docker)

</div>

---

## About this repository

This repository explores different programming languages and development tools through small, focused examples. It brings together language comparisons, HTTP server implementations, microcontroller experiments and technical documentation.

## Explore the repository

| Area | Description |
| :--- | :--- |
| 📚 [Introduction](./Introduction/Readme.md) | Compare languages using a common mathematical task. |
| 🌐 [HTTP Server](./HTTP%20Server/Readme.md) | Explore HTTP server implementations in different languages. |
| 🔌 [AVR](./AVR/AVR.md) | Embedded development and microcontroller notes. |
| 📊 [Mermaid](./Mermaid.md) | Diagram syntax and examples. |
| 🐳 [Docker configuration](./docker-compose.yml) | An Ubuntu-based environment for experimenting with the examples. |

## Programming languages

The [Introduction](./Introduction/Readme.md) section uses a common summation task to explore language syntax, tooling and execution. Individual pages contain installation instructions, code and timing examples where available.

### Available examples

| Topic | Languages and runtimes |
| :--- | :--- |
| Systems & low-level | [C](./Introduction/C.md) · [C++](./Introduction/CPP.md) · [NASM](./Introduction/NASM.md) · [Rust](./Introduction/Rust.md) |
| JVM ecosystem | [Groovy](./Introduction/Groovy.md) · [Java](./Introduction/Java.md) · [Kotlin](./Introduction/Kotlin.md) · [Scala](./Introduction/Scala.md) |
| JavaScript & TypeScript | [CoffeeScript](./Introduction/CoffeeScript.md) · [JavaScript (Node.js)](./Introduction/NodeJS.md) · [TypeScript](./Introduction/TypeScript.md) · [Deno](./Introduction/Deno.md) |
| Functional & concurrent | [Elixir](./Introduction/Elixir.md) · [Erlang](./Introduction/Erlang.md) · [Haskell](./Introduction/Haskell.md) |
| Scripting & automation | [Lua](./Introduction/Lua.md) · [Perl](./Introduction/Perl.md) · [PHP](./Introduction/PHP.md) · [Python](./Introduction/Python.md) · [Ruby](./Introduction/Ruby.md) · [Shell (Bash)](./Introduction/Bash.md) |
| Other languages & data | [COBOL](./Introduction/COBOL.md) · [Go](./Introduction/Go.md) · [Pascal](./Introduction/Pascal.md) · [SQL](./Introduction/SQL.md) · [Swift](./Introduction/Swift.md) |

### Coverage

**26 of 59 entries documented (44%)**

`█████████░░░░░░░░░░░` 44%

<details>
<summary>View remaining topics (33)</summary>

- [ ] Agda
- [ ] BF
- [ ] CFML
- [ ] Clojure
- [ ] CommonLisp
- [ ] Coq
- [ ] Crystal
- [ ] C#
- [ ] D
- [ ] Dart
- [ ] Elm
- [ ] Factor
- [ ] Forth
- [ ] Fortran
- [ ] F#
- [ ] Haxe
- [ ] Idris
- [ ] Julia
- [ ] λ Calculus
- [ ] Lean
- [ ] Nim
- [ ] Objective-C
- [ ] OCaml
- [ ] PowerShell
- [ ] Prolog
- [ ] PureScript
- [ ] R
- [ ] Racket
- [ ] Raku
- [ ] Reason
- [ ] RISC-V
- [ ] Solidity
- [ ] VB

</details>

> [!NOTE]
> Coverage indicates that a documentation page exists, not that every example has been tested against current toolchain versions. Timing results are illustrative, not standardized benchmarks.

## HTTP servers

Explore the same general task across different ecosystems:

| Language | Example |
| :--- | :--- |
| Java | [HTTP server](./HTTP%20Server/Java.md) |
| JavaScript (Node.js) | [HTTP server](./HTTP%20Server/NodeJS.md) |
| Python | [HTTP server](./HTTP%20Server/Python.md) |

## Embedded systems

| Topic | Documentation |
| :--- | :--- |
| AVR microcontrollers | [Toolchain, Makefile and flashing example](./AVR/AVR.md) |
| LYWSD02MMC | [Device notes](./AVR/LYWSD02MMC.md) |

## Diagrams

[Mermaid examples](./Mermaid.md) demonstrate how to describe diagrams directly in Markdown.

## Getting started with Docker

The root [Dockerfile](./Dockerfile) and [Compose configuration](./docker-compose.yml) provide a minimal Ubuntu container. Install the language-specific tools by following the corresponding documentation.

**Prerequisites:** Git, Docker and Docker Compose.

```bash
git clone https://github.com/bderevyaga/bderevyaga.git
cd bderevyaga

docker compose up -d --build
docker compose exec server /bin/bash
```

When finished, exit the container and stop the environment:

```bash
docker compose down
```

The Compose configuration uses a named volume mounted at `/server`; it does not bind-mount the repository or automatically install language runtimes.

---

<div align="center">

Explore · Experiment · Learn

[GitHub profile](https://github.com/bderevyaga)

</div>

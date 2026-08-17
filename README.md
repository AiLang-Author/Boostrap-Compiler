# Bootstrap-Compiler

This is the original **Python bootstrap compiler** for [AiLang](https://github.com/AiLang-Author/AiLang) — a verb-first, low-level programming language with built-in library abstraction, cache-aware memory pools, and a native x86-64 backend. AiLang has since moved to a self-hosted compiler; this repo preserves the Python implementation that got the language off the ground and compiled its first working programs.

---

## What is AiLang?

AiLang is a low-level language that compiles straight to x86-64 with no C/LLVM dependency in the codegen path. It leans on a deep, explicit keyword/primitive set (arithmetic, bitwise, memory, hardware, atomics, concurrency) instead of implicit operators and syntactic sugar, with debugging treated as a first-class primitive rather than something bolted on. Programs frequently compile to executables in the 8–12KB range with zero runtime/GC overhead.

See the full language pitch and design rationale in [`Development Progress Read Me.md`](./Development%20Progress%20Read%20Me.md), the grammar in [`Language Docs BNF grammar etc/`](./Language%20Docs%20BNF%20grammar%20etc/), and the full manual set in [`Programming_Manual/`](./Programming_Manual/).

## Repo layout

```
main.py                  # CLI entry point — compile .ailang source to an executable
import_resolver.py       # Resolves AiLang import/library statements before parsing
ailang_parser/           # Lexer, parser, and AST (modular: lexer_modules/, parser_modules/, ast_modules/)
ailang_compiler/         # AST -> x86-64 codegen (ELF generation, assembler, VM ops, memory/pool managers)
aimacro_frontend/        # AIMacro-to-AiLang translator front end
Programming_Manual/      # Language reference manuals (arithmetic, arrays, concurrency, memory, debug, etc.)
Language Docs BNF grammar etc/   # Formal language spec and BNF grammar
```

## Quick start

Requires Python 3.

```bash
git clone https://github.com/AiLang-Author/Boostrap-Compiler.git
cd Boostrap-Compiler

cat > hello.ailang << 'EOF'
PrintMessage("Hello, AiLang!")
EOF

python3 main.py hello.ailang
./hello_exec
```

Debug builds:

```bash
python3 main.py -D  hello.ailang   # debug level 1
python3 main.py -D2 hello.ailang   # debug level 2 (verbose)
python3 main.py -D3 hello.ailang   # debug level 3 (all)
```

Kernel-mode VM ops (privileged):

```bash
python3 main.py --vm-mode kernel hello.ailang
```

Run `python3 main.py --help` for the full flag set (performance profiling, custom output name, import resolution, roast-mode diagnostics, etc.).

## License

Free for personal, academic, and research use. Commercial licensing available for production use — see [`License.md`](./License.md) and [`Commercial License Request.md`](./Commercial%20License%20Request.md).

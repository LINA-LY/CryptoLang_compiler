# CryptoLang Compiler

A compiler for CryptoLang, a small language we designed around cryptographic operations. The project was built twice — once by hand in pure C, and once using Flex and Bison (this repo).

## What the language looks like

```
@protocol MyProgram

@keyspace {
    byte :: counter = 5;
    key256 :: mykey = 0xABCD;
}

@main {
    plain :: msg = "Hello";
    cipher :: enc = msg @> mykey;
    -> enc;
}

@endprotocol
```

Types like `plain`, `cipher`, `hash`, `key256` are built into the language. `@>` encrypts, `<@` decrypts, `#>` hashes.

## How to build

You need `gcc`, `flex`, and `bison` installed.

```bash
make
```

The binary ends up in `bin/cryptolang`.

## How to run

```bash
# Full compilation (lexer + parser + symbol table + quadruplets)
./bin/cryptolang program.crypt

# Lexer only
./bin/cryptolang -l program.crypt

# Parser only
./bin/cryptolang -p program.crypt
```

## What it outputs

When you compile a valid program it prints:
- the symbol table (all declared variables, their types, and whether they were used)
- the quadruplets (intermediate code in the form `operator | arg1 | arg2 | result`)
- a summary with the number of variables, quadruplets, and lines analyzed

## Project structure

```
src/
├── main.c                  # Entry point, handles CLI flags
├── lexer/
│   ├── cryptolang.l        # Flex rules (tokenizer)
│   └── cryptolang.y        # Bison grammar (parser + semantic actions)
├── symbol_table/
│   ├── ts.c / ts.h         # Symbol table
└── quadruplets/
    ├── quadruplets.c / .h  # Intermediate code generation
```

## Clean up

```bash
make clean
```

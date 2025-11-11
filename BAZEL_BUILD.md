# Building Sail with Bazel

This directory contains Bazel build configuration for the Sail ISA Definition Language compiler.

## Overview

Sail uses the OCaml/Dune build system natively. The Bazel integration wraps the existing Dune build to make Sail accessible as a tool within the larger Bazel workspace.

## Prerequisites

The OCaml toolchain and Sail dependencies are **pre-installed in the development container**. No setup is required.

The Dockerfile automatically installs:
- OCaml 5.1.0 (via opam)
- Dune build system
- All Sail dependencies (lem, linksem, pprint, yojson, menhir, etc.)
- System libraries: gmp, z3, pkg-config

Simply use the dev container and proceed to [Building with Bazel](#building-with-bazel).

## Building with Bazel

### Build the Sail compiler

```bash
# From the workspace root
bazel build //opensource/external/sail:build_sail
```

This will:
1. Invoke Dune to compile the Sail compiler
2. Generate the `sail_compiler` binary
3. Package the Sail library files

### Build the Sail wrapper

```bash
bazel build //opensource/external/sail:sail_wrapper
```

This creates a wrapper script that can be used to run the Sail compiler.

## Running Tests

Sail includes extensive test suites. To run them with Bazel:

### Core tests
```bash
bazel test //opensource/external/sail:sail_core_tests
```

### All tests
```bash
bazel test //opensource/external/sail:sail_tests
```

**Note:** Tests are marked as `manual`, so they only run when explicitly requested with `bazel test`.

## Using Sail in Other Bazel Targets

To use the Sail compiler in other Bazel targets:

```python
genrule(
    name = "my_isa_model",
    srcs = ["my_model.sail"],
    outs = ["my_model.c"],
    tools = ["//opensource/external/sail:sail_wrapper"],
    cmd = "$(location //opensource/external/sail:sail_wrapper) -c $(SRCS) -o $(OUTS)",
)
```

## Troubleshooting

### "dune: command not found"

This should not happen in the dev container. If you see this error, rebuild the container:

```bash
# Using VS Code Dev Containers
# Press F1 → "Dev Containers: Rebuild Container"

# Using docker-compose
docker compose -f docker-compose.dev.yml build --no-cache
```

### "z3: command not found"

Z3 is pre-installed in the dev container. If missing, rebuild the container:

```bash
docker compose -f docker-compose.dev.yml build --no-cache
```

### Build fails with dependency errors

Dependencies are pre-installed in the dev container. If you encounter dependency errors, this indicates a container issue. Rebuild the container:

```bash
# Using VS Code Dev Containers
# Press F1 → "Dev Containers: Rebuild Container"

# Using docker-compose
docker compose -f docker-compose.dev.yml build --no-cache
```

## Architecture Notes

### Why wrap Dune instead of using pure Bazel?

1. **Sail's complexity:** Sail has a complex build process with:
   - Multiple OCaml libraries and backends
   - Code generation steps (ott, lem, menhir)
   - Extensive dependencies on the OCaml ecosystem

2. **Maintenance burden:** Rewriting the build in pure Bazel would require:
   - Implementing OCaml compilation rules
   - Managing transitive dependencies
   - Keeping in sync with upstream Sail changes

3. **Best practice:** Wrapping the existing build system is the recommended approach for external dependencies with well-established build systems.

### Integration Points

The Bazel configuration provides:
- **Build targets:** `build_sail`, `sail_wrapper`
- **Test targets:** `sail_core_tests`, `sail_tests`
- **Visibility:** Public visibility for use by other workspace packages
- **Outputs:** Compiled binaries and library archives

## Future Improvements

Potential enhancements to consider:

1. **Hermetic builds:** Package OCaml toolchain and dependencies as Bazel external dependencies
2. **Caching:** Improve build caching for incremental builds
3. **Cross-compilation:** Support building for different target architectures
4. **Rule integration:** If `rules_ocaml` gains bzlmod support, consider migrating to native Bazel rules

## References

- [Sail GitHub Repository](https://github.com/rems-project/sail)
- [Sail Installation Guide](INSTALL.md)
- [Dune Documentation](https://dune.readthedocs.io/)
- [Bazel External Dependencies](https://bazel.build/external/overview)

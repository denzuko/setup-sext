# setup-sext

A GitHub Action to install [`sext`](https://github.com/denzuko/sext)
(dump Common Lisp source as a structured AST JSON object) for use by
later steps in a workflow.

There's no tagged `sext` release or pre-built binary artifact yet, so
this always builds from source (Roswell + qlot + `ros build`) -- the
build is cached by resolved commit SHA, so it only actually rebuilds
when the target `sext` ref's underlying commit changes, not on every
run.

## Usage

```yaml
- uses: denzuko/setup-sext@v1
  # optional:
  with:
    version: develop  # branch, tag, or commit SHA; default: develop

- run: sext path/to/source.lisp
```

Puts `sext` on `PATH` for subsequent steps. See
[`denzuko/sext`](https://github.com/denzuko/sext) (the action, not
just the tool) for a higher-level action that calls `sext` against a
file or directory and writes combined JSON output, if you don't need
to invoke `sext` directly yourself.

## Outputs

| Output | Description |
|---|---|
| `sext-path` | Absolute path to the installed `sext` binary |

## Known limitations

`sext` itself currently can only successfully dump source where every
called function is a standard/built-in Common Lisp function or already
loaded into the running image -- not a function merely defined
elsewhere in the same project, even earlier in the same file (see
[denzuko/sext#14](https://github.com/denzuko/sext/issues/14)). This
action only installs `sext`; it doesn't change what `sext` itself can
successfully analyze.

## License

BSD-2-Clause.

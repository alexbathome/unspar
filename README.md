# unspar

`unspar` converts sparse files to and from the **unsparsed format**. This
format stores the file's apparent size and the offsets and contents of its
data regions, without storing the holes.

Use it to move sparse files through tools that do not preserve holes, such as
[Go's tar.Writer](https://github.com/golang/go/issues/13548).

## Installation

```
go install github.com/alexbathome/unspar@latest
```

## Usage

Convert a sparse file to the unsparsed format:

```bash
unspar file.sparse file.unsparse
```

Restore a sparse file from the unsparsed format:

```bash
unspar -s file.unsparse restored.sparse
```

To identify the unsparsed format with `file(1)`, save the bundled magic rules:

```bash
unspar --magic > unspar.magic
file -m unspar.magic file.unsparse
```

Run `unspar --help` for all options or `unspar --man | mandoc -a` to read
the generated man page.

# FormatCore

The shared core of five parser and writer libraries for the
[Beef programming language](https://www.beeflang.org/):

| Library | Format |
|---|---|
| [TomlBeef](https://github.com/mdsitton/TomlBeef) | TOML 1.1 |
| [KdlBeef](https://github.com/mdsitton/KdlBeef) | KDL 2.0 |
| [XmlBeef](https://github.com/mdsitton/XmlBeef) | XML 1.0 with namespaces |
| [JsonBeef](https://github.com/mdsitton/JsonBeef) | JSON, with JSONC, JSON5 and JSON Lines as options |
| [YamlBeef](https://github.com/mdsitton/YamlBeef) | YAML 1.2 |

A format library is part grammar, part machinery: reading input through a window, validating UTF-8,
locating errors, storing nodes, converting numbers, generating typed readers and writers. FormatCore
holds one tested copy of the machinery, so a fix or a speedup reaches every library.

**Looking for a parser?** Use one of the libraries above. They depend on FormatCore, and BeefBuild
fetches it for you.

**Status:** version 0.1.7. All five libraries use it, on Linux and Windows. It is made for them: apart
from a few public types, everything is `internal` and may change between versions.

## What is in it

| Area | Folder | What it does |
|---|---|---|
| Text | [`Text/`](src/FormatCore/Text) | UTF-8 validation, decoding and encoding; scanning 8 and 16 bytes at a time; a format's character and newline rules as a policy (`ITextPolicy`) |
| Input | [`Input/`](src/FormatCore/Input) | Cursors over memory and streams behind one interface, so a reader is written once; line counting; input limits |
| Encodings | [`Encoding/`](src/FormatCore/Encoding) | Detecting UTF-16, UTF-32 and single-byte encodings, and reading them as UTF-8 |
| Errors | [`Diagnostics/`](src/FormatCore/Diagnostics) | `ParseError` with source, line, column and path; `Diagnostic`, a copy to keep; collecting errors instead of stopping |
| Storage | [`Storage/`](src/FormatCore/Storage), [`Document/`](src/FormatCore/Document) | Text arenas, node trees, name tables, and maps with a seeded hash against collision attacks |
| Numbers | [`Numbers/`](src/FormatCore/Numbers) | Correctly rounded parsing, shortest round-trip printing, big integers, all independent of the system's culture |
| Typed mapping | [`Mapping/`](src/FormatCore/Mapping) | The compile-time framework behind `[TomlObject]`, `[KdlObject]`, `[XmlObject]`, `[JsonObject]` and `[YamlObject]` |

Two more parts are for development only:

- [`Testing/`](Testing) is a separate project with helpers for test programs and benchmarks.
- [`tools/`](tools) and [`bench-kit/`](bench-kit) hold the scripts the libraries share.
  `tools/sync.sh` copies them into each repository and checks that the copies still match.

Sharing the code costs nothing at run time: in a [measured example](docs/beef-sharing-experiments.md),
a scanner in a separate project compiled to the same machine code as one in the same project.

## Building a format library on it

Add it to the library's `BeefProj.toml`:

```toml
[Dependencies]
corlib = "*"
FormatCore = {Git = "https://github.com/mdsitton/FormatCore.git", Version = "0.1"}
```

BeefBuild fetches the newest `v0.1.x` tag and pins it in the workspace's `BeefSpace_Lock.toml`. To move
to a newer tag, delete that file and build again.

The building blocks are `internal`, so each file that uses them needs `using internal FormatCore;`.
Types your users see get your own name through a `typealias`. A reader for a "format" that is a single
number:

```beef
using System;
using FormatCore;
using internal FormatCore;

namespace NumberBeef;

public enum NumberErrorKind : uint8
{
	InvalidUtf8,
	InvalidNumber
}

/// The error type your users see.
public typealias NumberParseError = FormatCore.ParseError<NumberErrorKind>;

public static class NumberReader
{
	public static Result<double, NumberParseError> Read(StringView text)
	{
		// PlainUtf8Text: any well-formed UTF-8, with LF, CR and CRLF newlines
		let message = scope String();
		int invalid = Utf8.FindInvalid<PlainUtf8Text>(text.Ptr, 0, text.Length, message, ?, let length);
		if (invalid >= 0)
			return .Err(NumberParseError.At<PlainUtf8Text>(.InvalidUtf8, message, text, invalid, length));
		if (!DecimalParse.ParseDouble(text, let value))
			return .Err(NumberParseError.At<PlainUtf8Text>(.InvalidNumber, "Expected a number", text, 0, text.Length));
		return value;
	}
}
```

`Read("1.5e3")` gives `1500`, and `Read("abc")` the error `1:1: Expected a number`.

For more:

- [`docs/architecture.md`](docs/architecture.md) describes every component and the reasons behind it.
- [`tests/toy`](tests/toy/src) is a complete small format on the typed-mapping framework.
- YamlBeef was built on FormatCore from its first version, so it is the best library to read as an
  example.

## Building and testing

Clone the repository and run these in it. The tests cover FormatCore, its testing helpers and the toy
format.

```sh
beefbuild -test                       # the tests, with Debug checks
beefbuild -test -config=TestRelease   # the same, optimized
bash ./test-leaks.sh                  # under LeakSanitizer
bash ./test-codegen.sh                # typed mapping: what must build, and what must stop the build
bash tests/registry/run.sh            # typed mapping across several projects
bash ./win-test.sh                    # the Windows build, on Linux through Proton
```

[`docs/status.md`](docs/status.md) lists the expected results. A change to a component is also checked in
the libraries that use it: their own tests, and their instructions per input byte before and after.

## Documentation

| Document | Contents |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | The design as built |
| [`docs/status.md`](docs/status.md) | Current state, expected test results, open items |
| [`docs/migration.md`](docs/migration.md) | How the first four libraries moved onto FormatCore, and what it changed |
| [`docs/beef-sharing-experiments.md`](docs/beef-sharing-experiments.md) | How Beef handles generics, inlining and compile-time code across projects, measured |
| [`docs/plan.md`](docs/plan.md) | The original plan |
| [`docs/survey-input.md`](docs/survey-input.md), [`survey-data.md`](docs/survey-data.md), [`survey-typed-and-tooling.md`](docs/survey-typed-and-tooling.md) | What the first four libraries had in common before FormatCore |

## License

MIT (see [`LICENSE`](LICENSE)).

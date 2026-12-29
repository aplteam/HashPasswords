# HashPasswords

Salting and hashing passwords in Dyalog APL on Windows, Linux and macOS.

## Overview

`HashPasswords` creates random salts and computes SHA-256 hashes, so that an application can store passwords without ever keeping them in clear text.

**Note:** a single SHA-256 is fast to compute, so it does not protect short or common passwords well. The section "Limitations" in the [documentation](#documentation) has the details.

## Installation

`HashPasswords` is available as a [Tatin](https://tatin.dev) package. To try it out, load it into the workspace:

```apl
      ]Tatin.LoadPackages H@aplteam-HashPasswords
```

To add it to a project, install it into the folder that holds the project's packages:

```apl
      ]Tatin.InstallPackages aplteam-HashPasswords /path/to/packages
```

## A quick example

```apl
      salt←H.CreateSalt 16
      hash←H.Hash salt,'MySecretPassword'
      hash≡H.Hash salt,'MySecretPassword'
1
      hash≡H.Hash salt,'mysecretpassword'
0
```

## Documentation

The documentation comes with the package. Once it is loaded, this displays it in the browser:

```apl
      ]ADOC H
```

It covers the requirements, all functions, salting, the limitations and the Conga libraries needed on Linux and macOS. Without Dyalog you can read its [source](APLSource/HashPasswords/ADOC_Doc.apla) here on GitHub.

## Development

The project is managed by [Cider](https://github.com/aplteam/Cider "Link to Cider, a project manager"), the Dyalog APL project manager. Once it is open:

* `#.HashPasswords.TestCases.RunTests` runs the test suite and asks a few questions
* `#.HashPasswords.TestCases.RunTestsInBatchMode` runs it without asking anything
* `#.HashPasswords.Admin.Make 1` builds a new version of the package into `Dist/`

Test 900 compares the hashes produced on Windows, Linux and macOS. It can only run after the test suite has been run on all three platforms against the same project folder.

## License

MIT, see [LICENSE](LICENSE).

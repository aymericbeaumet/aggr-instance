---
title: Go 1.28 Release Candidate is released
link: https://go.dev/doc/go1.28
source: hnrss-org
published: 2026-12-17T17:08:18Z
updated: 2026-12-17T17:08:18Z
first_seen: 2026-12-17T23:00:36.153777288Z
authors:
- typical182
content: extracted
html: 2026-12-17-go-1-28-release-candidate-is-released.html
remote_preview:
  url: https://go.dev/doc/gopher/gopher5logo.jpg
---

## DRAFT RELEASE NOTES

**Go 1.28 is not yet released. These are work-in-progress release notes. Go 1.28 is expected to be released in February 2027.**

## Introduction to Go 1.28

Go 1.28 makes everyday code cleaner and builds leaner. You can now drop repetitive [composite literal types](https://go.dev/doc/go1.28#language) whenever Go can infer them. [Builds are typically about 20% faster](https://go.dev/doc/go1.28#buildspeed) thanks to improved build parallelism, less work when compiling generics, and other optimizations, while [smarter build cache trimming](https://go.dev/doc/go1.28#build-cache-trimming) and roughly [20% smaller object files](https://go.dev/doc/go1.28#buildspeed) cut disk usage—especially helpful when running many agents in parallel or building inside constrained environments like sandboxes and small VMs. On WebAssembly, a new [32-bit `wasip1/wasm32` port](https://go.dev/doc/go1.28#wasm) improves host interoperability and cuts memory usage, while experimental support for [WebAssembly stack switching](https://go.dev/doc/go1.28#wasm) produces smaller, faster binaries.

For faster production services with better diagnostics, the new [SIMD APIs](https://go.dev/doc/go1.28#simd) unlock hardware vector speedups via a portable API that runs everywhere and adapts to the host CPU, plus architecture-specific APIs for direct access to the breadth of low-level instructions. Meanwhile, a new [`sync.Counter`](https://go.dev/doc/go1.28#sync) avoids contention on heavily updated counters, and a new [process memory profile](https://go.dev/doc/go1.28#procmem-profile) closes the gap between traditional heap profiles and actual RAM footprint. HTTP servers can guard against oversized inputs with a hardened [form-parsing API](https://go.dev/doc/go1.28#net-http), while clients get a rewritten [`net/http.Transport` connection pool](https://go.dev/doc/go1.28#net-http) with consistent limits across HTTP/1 and HTTP/2 and fewer redundant HTTP/2 connections.

Security gets stronger as Go accelerates its transition to post-quantum cryptography, adding [ML-DSA-44 verification for `sum.golang.org`](https://go.dev/doc/go1.28#go-command) and tightening TLS defaults and controls around 256-bit ECC, alongside optimizations that speed up ML-KEM, ML-DSA, and SHA-3. Go 1.28 also adds automatic [TLS certificate revocation](https://go.dev/doc/go1.28#upki) checks.

Finally, Go 1.28 previews two major toolchain experiments. With `GOEXPERIMENT=vetfiles`, package authors can ship [guardrails for their own APIs](https://go.dev/doc/go1.28#vetfiles): custom static analyzers that `go test` runs automatically on the package and any package that imports it, catching misuse without the need to configure or run separate analyzer tools. With `GOEXPERIMENT=cgobindings`, you can try [cgo without a C toolchain](https://go.dev/doc/go1.28#cgo), allowing Go packages to call into precompiled C libraries with no C compiler needed at build time.

In addition to these highlights, the release includes many other improvements to make Go faster, leaner, safer, and easier to use for humans and agents alike.

## Changes to the language

Go 1.28 allows [omitting the type](https://go.dev/ref/spec#Omitting_composite_literal_types) of a [composite literal](https://go.dev/ref/spec#Composite_literals) whenever its type can be [inferred](https://go.dev/issue/12854) from [assignment context](https://go.dev/ref/spec#Assignability). Previously, a composite literal could omit its type only when appearing within an enclosing array, slice, or map literal.

```
type Point struct{ X, Y float64 }

var origin Point  = {}      // Point{}
var ptr    *Point = {1, 2}  // &Point{1, 2}
```

Starting with Go 1.28, the [conversion](https://go.dev/ref/spec#Conversions_to_and_from_a_string_type) of an integer value `x` to a string type is valid only if `x`’s underlying type is `byte` or `rune`, or if `x` is an untyped rune constant. The ability to convert any integer value to a string type has been removed. This new restriction lifts a long-existing `vet` check to the language level. See [issue #3939](https://go.dev/issue/3939) for a discussion of this change.

```
string('a')     // "a"
string(97)      // invalid: 97 is not a rune constant
```

## Tools

### Build speed

The `go` command and the compiler employ an optimization called “[early export](https://go.dev/issue/15734)” to reduce the latency on the critical path of the build: as soon as the compiler has finished type checking, it writes the export data and notifies the build system, which unblocks the next downstream compilation without waiting for the compiler to finish its main task of generating object code.

In addition, the compiler does [less work](https://go.dev/cl/856943) when compiling generics and creates roughly 20% smaller object files on average.

Based on these and many other optimizations, builds are typically about 20% faster in Go 1.28.

### Go command

The `GOFIPS140=certified` alias now selects v1.26.0 of the [FIPS 140-3 Go Cryptographic Module](https://go.dev/doc/security/fips140), which obtained [CMVP Certificate #5581](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5581).

The `GOAMD64` environment variable now accepts a new value `local`, which selects the highest microarchitecture level (`v1`–`v4`) supported by the local CPU.

When verifying signatures from `sum.golang.org`, the Go command now requires an ML-DSA-44 signature in addition to the existing Ed25519 signature. Setting `GOSUMDB` to explicitly use only the Ed25519 key (`GOSUMDB=sum.golang.org+033de0ae+Ac4zctda0e5eza+HJyk9SxEdh+s3Ux18htTTAD8OuAn8`) restores the previous behavior.

The `go` command now trims the build cache more promptly when triggered by size growth, removing entries that have not been reused, in addition to the existing time-based trimming. On Linux, the `go` command now does a best effort detection of a nearly full disk to trigger trimming the cache and skip caching new object files. This can be disabled by setting `GOEXPERIMENT=notrimbuildcache`.

Passing `-h` or `-help` to a `go` subcommand now prints the command’s flags and their descriptions.

### Cgo

Go 1.28 introduces a new experimental mechanism for Go to interoperate with C libraries, which can be enabled by setting `GOEXPERIMENT=cgobindings`, together with `CGO_ENABLED=bindings` or `CGO_ENABLED=1`. Using this mechanism, a Go package without other C code can call into a precompiled C library without the need for a C toolchain at Go build time. Please try this new mode if it is suitable for your cgo use cases. The experimental binding definitions and [`runtime/cgo`](https://go.dev/pkg/runtime/cgo) changes are subject to change in the future.

To support this feature, the `runtime/cgo` package has been written so that it also can be built without a C toolchain, and so that a full build in the experimental `cgobindings` mode can be done without a C toolchain. (`runtime/cgo` still requires a C toolchain when built with C sanitizers, but not when built with the Go race detector.) Please file an issue if you notice any regressions with this new implementation. You may set `GOEXPERIMENT=noruntimecgopurego` to disable it.

### `go test`: workspace-defined vet checks

This release includes a preview of a new way to publish and share automated guardrails without the need for explicit coordination across projects or centralized changes to the Go toolchain. This experimental [feature](https://go.dev/issue/82464), planned for Go 1.29, allows Go packages to declare additional static analyzers that `go test` should automatically run when testing either the package itself, or other packages that import it. This makes it easy to statically enforce your project’s internal “housekeeping” invariants or detect misuse of its API by clients across the Go ecosystem.

When your environment includes `GOEXPERIMENT=vetfiles`, `go test` will read `go.vet` files in your project that specify additional [analyzers](https://go.dev/doc/go1.28#go_analysis) and the packages on which they should be run. Consider this example from the root directory of the hypothetical `example.com/db` module, which provides a database:

```
// analyzers for the database
enable ./...     example.com/db/internal/check.Housekeeping[*]
enable importers example.com/db/internal/check.SQLQuery
```

The first declaration causes the entire `Housekeeping` suite of analyzers to be run over all packages of the `example.com/db` module; these analyzers help enforce internal invariants of the database itself. The second declaration causes the `SQLQuery` analyzer to run over all packages that transitively import the `example.com/db` package. This allows the maintainers of the database to point out mistakes in their clients’ use of the database’s SQL query interface, in much the same way as `go vet` points out mistakes in calls to the `fmt.Printf` function.

For more information, read the proposed [design](https://go.googlesource.com/proposal/+/refs/changes/01/859301/6/design/82464-go-test-analyzers.md). We welcome your feedback.

### `go doc`

`go doc` no longer rewrites ASCII quote sequences (`''`, ``` `` ```) in doc comments into Unicode smart quotes.

### `go fix`

The `go fix` command contains several new analyzers:

- [`importcomment`](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/modernize#hdr-Analyzer_importcomment) removes comments after `package` declarations that provide the complete import path; they have been obsolete since Go 1.11 introduced modules.

- [`reflecttypeassert`](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/modernize#hdr-Analyzer_reflecttypeassert) suggests replacing two-valued type assertions on the result of `(reflect.Value).Interface` (`x, ok := v.Interface().(T)`) with `reflect.TypeAssert[T](v)`, added in Go 1.25, which avoids allocating the intermediate interface value.

- [`slicesclip`](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/modernize#hdr-Analyzer_slicesclip) suggests replacing full slice expressions of the form `x[:len(x):len(x)]`, which clip a slice’s capacity to its length, with the equivalent and more readable `slices.Clip(x)`, added in Go 1.21.

- [`stringintconv`](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/stringintconv) suggests replacing conversions of the form `string(x)`, where `x` is an integer type other than rune or byte, with an equivalent form: `string(rune(x))`, or `fmt.Sprintf("%c", x)`. As of Go 1.28, such conversions are rejected by the compiler in files whose Go version is go1.28 or later.

The existing `omitzero` analyzer was removed because it deletes `omitempty` tags, which were ignored in `encoding/json` but are read in `encoding/json/v2`.

### `go vet`

The new [`scannererr`](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/scannererr) analyzer checks for failure to handle scanner errors after a loop around [`bufio.Scanner.Scan`](https://go.dev/pkg/bufio#Scanner.Scan), which may cause scanning or I/O errors to go unreported.

The [`sqlrowserr`](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/sqlrowserr) analyzer performs a similar check for loops around [`sql.Rows.Next`](https://go.dev/pkg/database/sql#Rows.Next), so that iteration errors are correctly distinguished from a smaller result.

The [`printf`](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/printf) analyzer now reports formatting a pointer or channel value with `%d` (for files targeting Go 1.27 or later).

### `go fmt`

`cmd/gofmt` and `go fmt` no longer rewrite ASCII quote sequences (`''`, ``` `` ```) in doc comments into Unicode smart quotes.

### Test2json

When invoked with a command (`go tool test2json cmd...`), `test2json` now synthesizes an `"output"` JSON event if the command exits with a non-zero status, matching the output of `go test -json`.

### Changes to type export data

The large majority of Go users are unaffected by this change, but for authors of build systems or analysis tools that might be doing manual inspection of compiler archives or other bespoke decoding of export data, some updates may be needed.

This release includes a major overhaul of type export data, which is the binary file format used to serialize the type information for a package. Export data enables separate compilation: it allows the compiler to emit just a summary of the API of a lower-level package then later use that summary when compiling a higher-level package that imports it.

Historically, we have provided a measure of interoperation between the two different forms of export data produced by the compiler and by Go’s standard library type checker `go/types`, whose export data could be read and written using the [`golang.org/x/tools/go/gcexportdata`](https://pkg.go.dev/golang.org/x/tools/go/gcexportdata) package. However, this compatibility imposed a major drag on compiler developers. This release [decouples](https://go.dev/issue/69491) the two formats so that the compiler’s (“unified”) format is internal, produced and consumed only by the compiler, using an unstable protocol that allows it to be easily changed by compiler developers at any time. The `gcexportdata` package will no longer be able to read this format.

The standard library includes a new package, [`go/types/exportdata`](https://go.dev/pkg/go/types/exportdata), which provides functions to encode and decode [`types.Package`](https://go.dev/pkg/go/types#Package) data structures in the stable, versioned (“indexed”) format. (The standard library previously provided the ability to decode this format via the largely deprecated [`go/importer`](https://go.dev/pkg/go/importer) package; the ability to encode is new.) All our public interfaces use this format. The `go list -export` command, which writes and reports the location of a file of export data for each listed package, uses this format. So too does the standard `go/importer` package, and the `golang.org/x/tools/go/gcexportdata` package (though neither of these should be used in new code).

The `go/types/exportdata` package also exposes the first public interface for writing export data in “shallow” form, which may be more efficient for interactive-latency applications such as gopls; see the package documentation for details. And it encodes source positions losslessly; previously, line numbers were preserved, but both column numbers and the effects of [`//line` directives](https://go.dev/wiki/Comments#line) were not.

As part of this work, the algorithm for computing build IDs as reported by `go list` has changed and might no longer agree with build IDs produced by `go build`. Importantly, build IDs are still deterministic, and any change to the input source causes the build ID to change. Note that the specific algorithm by which each tool reports its build ID is unspecified, and the two are allowed to differ.

## Runtime

### Process memory profile

A new profile type that breaks down the process’s memory usage into Go and non-Go memory is now available. It can be accessed as `procmem` via [`runtime/pprof.Lookup`](https://go.dev/pkg/runtime/pprof#Lookup) and [`net/http/pprof`](https://go.dev/pkg/net/http/pprof).

Go developers are often confused when the heap profile shows less than half of a process’s resident set size (RSS). That’s because it only accounts for live heap objects, leaving out dead objects (often around half the heap under default GC settings) and other Go and non-Go memory.

The `procmem` profile closes this gap. Go memory is taken from [`runtime/metrics`](https://go.dev/pkg/runtime/metrics) and split into the heap, stacks, and runtime metadata. The heap includes sampled live and dead objects from the most recent GC cycle. Non-Go memory, such as C allocations, is estimated from OS memory statistics (currently RSS on Linux and Darwin), so the profile typically totals RSS. On Linux, it is further split into file-backed/shared and anonymous memory.

Since `procmem` is a superset of the `inuse_space` heap profile, it should be preferred for most uses.

The runtime work supporting `procmem` can be disabled with `GODEBUG=procmemprofile=0`. If you encounter a need to set this `GODEBUG`, please [file an issue](https://go.dev/issue/new).

Special thanks to Felix Geisendörfer and Nick Ripley at Datadog for contributing this work.

## Compiler

[Generic type aliases](https://go.dev/ref/spec#Alias_declarations) were introduced in [Go 1.24](https://go.dev/doc/go1.24#language), but due to an oversight, the compiler and [`go/types`](https://go.dev/pkg/go/types) checked for language version Go 1.23 instead of Go 1.24. Starting with Go 1.28, declaring a generic type alias requires language version Go 1.24 or later. Packages targeting Go 1.23 (for instance, via `go 1.23` in `go.mod`) that declare generic type aliases will now be rejected unless updated to at least `go 1.24`. See [issue #83032](https://go.dev/issue/83032).

The compiler now rejects the conversion of a value to an interface type if the type contains [`runtime/cgo.Incomplete`](https://go.dev/pkg/runtime/cgo#Incomplete), such as a C struct type that is declared but not defined. Go does not necessarily have complete size or layout information for these types, so they must not be allocated on the Go heap, or copied by Go. A pointer to such a value can still be converted to an interface type.

## Linker

On macOS and iOS, the linker now supports emitting DWARF debug information into a separate file in `<out>.dSYM/Contents/Resources/DWARF/<out>`, instead of combining it into the output binary. By default, split DWARF is enabled for `-buildmode=c-shared` and `-buildmode=plugin`, and disabled for executables. (On macOS, `-buildmode=c-shared` previously defaulted to `-w` to omit DWARF; it now emits split DWARF by default.) When split DWARF is enabled, `go build` and `go test -c` output the `.dSYM` directory alongside the built binary, whereas `go install` does not install the `.dSYM` directory. `go clean` removes it along with the binary.

The `.dSYM` directory follows the platform convention used by the C toolchain and the `dsymutil` tool. LLDB understands this convention and will load the debug information automatically from the split DWARF file. (Note: LLDB does not understand compressed DWARF, so the binary needs to be built with the `-ldflags=-compressdwarf=0` build option.)

The [`debug/macho.File.DWARF`](https://go.dev/pkg/debug/macho#File.DWARF) method is also updated to load the debug information from the split DWARF file if available.

A linker command line option `-splitdwarf` can be used to enable or disable split DWARF. This option may be removed in a future Go release.

## Bootstrap

As mentioned in the [Go 1.26 release notes](https://go.dev/doc/go1.26#bootstrap), Go 1.28 now requires Go 1.26.0 or later for bootstrap. We expect that Go 1.30 will require a minor release of Go 1.28 or later for bootstrap.

## Standard library

### SIMD

Go now includes support for hardware-accelerated vector operations on `GOARCH=amd64`, `GOARCH=arm64`, `GOARCH=wasm`, and `GOARCH=wasm32`, as well as emulated support on all platforms. Vector operations—also known as SIMD or Single Instruction, Multiple Data—can dramatically improve performance when operating on large amounts of data, from numerical computations to Go’s own garbage collector.

Two new packages provide access to SIMD operations: [`simd`](https://go.dev/pkg/simd) and [`simd/archsimd`](https://go.dev/pkg/simd/archsimd). The `simd` package provides an API that is completely portable across architectures, old and new CPU models, and even different hardware vector sizes. It uses function multi-compilation, so a single binary can run across a range of CPU models while automatically taking advantage of the best SIMD capabilities and optimizations, as well as the widest supported vectors, detected at run time.

The `simd/archsimd` package provides architecture-specific APIs that differ between platforms, akin to how the [`syscall`](https://go.dev/pkg/syscall) package differs between operating systems. The `archsimd` API is broader than the `simd` API but also exposes more of the per-architecture complexities of SIMD code, such as CPU feature checks.

The two packages work together, and you can fluidly move data between them, so you get the best of both worlds: you can write portable SIMD code and dip into architecture-specific operations when you need a boost from a particular unusual instruction.

These packages and their compiler support can be disabled by setting `GOEXPERIMENT=nosimdstable` at build time. This setting is expected to be removed in a future release.

Additional experimental APIs, including arm64 SVE support and more coverage of amd64 AVX operations, are available by setting `GOEXPERIMENT=simd` at build time. These APIs are not subject to the [Go 1 compatibility promise](https://go.dev/doc/go1compat).

### TLS certificate revocation checking with UPKI

[`crypto/tls`](https://go.dev/pkg/crypto/tls/) clients now check end-entity server certificates against a local [UPKI revocation cache](https://c2sp.org/upki-revocation). If the cache reports a certificate as revoked, the handshake fails with a [`CertificateVerificationError`](https://go.dev/pkg/crypto/tls#CertificateVerificationError) wrapping [`ErrUPKIRevoked`](https://go.dev/pkg/crypto/tls#ErrUPKIRevoked).

Programs targeting Go 1.28 or later automatically look for a [user cache and then a system cache](https://go.dev/pkg/crypto/tls#UPKIRevocationConfig.Directory). A system component such as [rustls/upki](https://github.com/rustls/upki) is necessary to populate and maintain this cache. This may be provided by your operating system, or installed as a user. The [`GODEBUG` setting](https://go.dev/doc/godebug) `tlsupki=0` disables automatic discovery. Programs targeting Go 1.27 or earlier can opt in with `tlsupki=1`.

By default, verification proceeds if no cache is found, if the cache has no information about the certificate, or if the certificate has no embedded Signed Certificate Timestamps (SCTs). The new [`Config.UPKIRevocation`](https://go.dev/pkg/crypto/tls#Config.UPKIRevocation) field lets applications configure an explicit cache directory, change how inconclusive checks are handled, or disable checking entirely.

### New go/analysis package

The API of the Go analysis framework, first published in 2019 at [`golang.org/x/tools/go/analysis`](https://pkg.go.dev/golang.org/x/tools/go/analysis) as part of the Go 1.12 reorganization of `cmd/vet`, is now part of the standard library. The new [`go/analysis`](https://go.dev/pkg/go/analysis) package declares the types, such as [`Analyzer`](https://go.dev/pkg/go/analysis#Analyzer), [`Pass`](https://go.dev/pkg/go/analysis#Pass), and [`Diagnostic`](https://go.dev/pkg/go/analysis#Diagnostic), that define the interface between analysis drivers (such as `cmd/vet`, `gopls`, and `staticcheck`), and specific analyzers (sometimes called checks or linters). Aside from the package path, the actual API is identical.

Publishing these interfaces in the standard library is a necessary step towards [running workspace-defined vet checks in `go test`](https://go.dev/doc/go1.28#vetfiles), described above.

### New go/types/exportdata package

The new [`go/types/exportdata`](https://go.dev/pkg/go/types/exportdata) package provides a codec for type export data. [`Encode`](https://go.dev/pkg/go/types/exportdata#Encode) returns an encoding of a [`go/types.Package`](https://go.dev/pkg/go/types#Package), and [`Decode`](https://go.dev/pkg/go/types/exportdata#Decode) reconstructs the package from that encoding, allowing tools to save and reload type information without type-checking from source. The encoding may be “deep”, describing all objects reachable from the package’s API, or “shallow”, describing only the package’s own objects. This package may be used to decode the files produced by `go list -export`.

See the [Type export data](https://go.dev/doc/go1.28#exportdata) section for an overview.

### Minor changes to the library

#### [`crypto/ecdsa`](https://go.dev/pkg/crypto/ecdsa/)

[`SignASN1`](https://go.dev/pkg/crypto/ecdsa#SignASN1), [`Sign`](https://go.dev/pkg/crypto/ecdsa#Sign), and [`PrivateKey.Sign`](https://go.dev/pkg/crypto/ecdsa#PrivateKey.Sign) now return an error, and [`VerifyASN1`](https://go.dev/pkg/crypto/ecdsa#VerifyASN1) and [`Verify`](https://go.dev/pkg/crypto/ecdsa#Verify) now return false, if the hash is shorter than 16 bytes or longer than 64 bytes. Such inputs are not the output of a supported hash function, and suggest a message is being passed instead of its hash, which can be severely insecure.

#### [`crypto/tls`](https://go.dev/pkg/crypto/tls/)

The `signature_algorithms_cert` extension is no longer sent, because some middleboxes reject it when it includes ML-DSA. As a result, support for SHA-1 signatures in certificates is no longer advertised by default. The extension can be re-enabled, without ML-DSA, with the `tlssigalgscert=1` `GODEBUG` option.

#### [`crypto/x509`](https://go.dev/pkg/crypto/x509/)

[`ParseCertificate`](https://go.dev/pkg/crypto/x509#ParseCertificate), [`ParseCertificateRequest`](https://go.dev/pkg/crypto/x509#ParseCertificateRequest), [`ParseRevocationList`](https://go.dev/pkg/crypto/x509#ParseRevocationList) and [`ParsePKIXPublicKey`](https://go.dev/pkg/crypto/x509#ParsePKIXPublicKey) now reject trailing data after the parameters of an AlgorithmIdentifier, after the RSAPublicKey structure of an RSA public key and after its public exponent, and after the named curve of an ECDSA public key.

[`ParseECPrivateKey`](https://go.dev/pkg/crypto/x509#ParseECPrivateKey) now rejects trailing data after the ECPrivateKey structure, matching [`ParsePKCS1PrivateKey`](https://go.dev/pkg/crypto/x509#ParsePKCS1PrivateKey). This also applies to EC keys embedded in PKCS #8 and parsed with [`ParsePKCS8PrivateKey`](https://go.dev/pkg/crypto/x509#ParsePKCS8PrivateKey).

[`ParseCertificate`](https://go.dev/pkg/crypto/x509#ParseCertificate) and [`ParseCertificateRequest`](https://go.dev/pkg/crypto/x509#ParseCertificateRequest) now reject trailing data after the value of the key usage, basic constraints, subject alternative name, extended key usage and certificate policies extensions.

Signature algorithm parameters other than NULL or absent for RSA PKCS #1 v1.5 and ECDSA are no longer accepted in certificates, certificate requests, and revocation lists.

#### [`debug/macho`](https://go.dev/pkg/debug/macho/)

If a Mach-O file does not contain DWARF sections, [`File.DWARF`](https://go.dev/pkg/debug/macho#File.DWARF) now loads the debug information from the associated split DWARF file in `<file>.dSYM/Contents/Resources/DWARF/<file>` if available.

#### [`debug/pe`](https://go.dev/pkg/debug/pe/)

The [`ImportDirectory`](https://go.dev/pkg/debug/pe#ImportDirectory) type is now marked as deprecated. It was exported by accident, is an internal detail of the package, and should not be used directly.

#### [`embed`](https://go.dev/pkg/embed/)

The `ReadAt` methods of files returned by [`embed.FS`](https://go.dev/pkg/embed#FS) now return [`io.EOF`](https://go.dev/pkg/io#EOF) when called with an offset at or beyond the end of the file, as required by [`io.ReaderAt`](https://go.dev/pkg/io#ReaderAt).

#### [`encoding/base32`](https://go.dev/pkg/encoding/base32/)

[`Encoding.EncodedLen`](https://go.dev/pkg/encoding/base32#Encoding.EncodedLen) now panics if the encoded length overflows `int`, rather than returning a negative number.

#### [`encoding/base64`](https://go.dev/pkg/encoding/base64/)

[`Encoding.EncodedLen`](https://go.dev/pkg/encoding/base64#Encoding.EncodedLen) now panics if the encoded length overflows `int`, rather than returning a negative number.

#### [`flag`](https://go.dev/pkg/flag/)

The new [`FlagSet.All`](https://go.dev/pkg/flag#FlagSet.All) method returns an iterator over all the flags in the `FlagSet`; the function [`All`](https://go.dev/pkg/flag#All) does the same for the global [`CommandLine`](https://go.dev/pkg/flag#CommandLine) flag set. The new [`Flag.IsSet`](https://go.dev/pkg/flag#Flag.IsSet) field indicates whether the flag has been set.

#### [`go/build`](https://go.dev/pkg/go/build/)

The [`ArchChar`](https://go.dev/pkg/go/build#ArchChar) function is deprecated, as it no longer varies by architecture.

#### [`go/doc`](https://go.dev/pkg/go/doc/)

The new [`Deprecated`](https://go.dev/pkg/go/doc#Deprecated) function reports the deprecation notice in a doc comment, if any.

Doc comment parsing no longer rewrites ASCII quote sequences (`''`, ``` `` ```) into Unicode smart quotes.

#### [`go/format`](https://go.dev/pkg/go/format/)

Formatting Go source code no longer rewrites ASCII quote sequences (`''`, ``` `` ```) in doc comments into Unicode smart quotes.

#### [`go/parser`](https://go.dev/pkg/go/parser/)

The [`ResolveFile`](https://go.dev/pkg/go/parser#ResolveFile) function performs legacy syntactic identifier resolution on an [`ast.File`](https://go.dev/pkg/go/ast#File) syntax tree. This resolution is deprecated; new applications should instead use [`go/types`](https://go.dev/pkg/go/types). This function is provided to ease the transition away from the old resolution in applications that mostly parse files in [`SkipObjectResolution`](https://go.dev/pkg/go/parser#SkipObjectResolution) mode but later encounter some cases where the old resolution is needed.

#### [`go/types`](https://go.dev/pkg/go/types/)

The new [`CommonUnderlying`](https://go.dev/pkg/go/types#CommonUnderlying) function returns the common underlying type (if any) of the types in a type set. If its argument is a type parameter, the result is the single underlying type (if it exists) of all types in its constraint’s type set; otherwise, the result is the type’s underlying type. (This is equivalent to the “core type” concept formerly used in the Go specification.)

The new [`StrictlyComparable`](https://go.dev/pkg/go/types#StrictlyComparable) function reports whether values of a given type are [strictly comparable](https://go.dev/ref/spec#Comparison_operators).

The new [`NewTypeList`](https://go.dev/pkg/go/types#NewTypeList) and [`NewTypeParamList`](https://go.dev/pkg/go/types#NewTypeParamList) functions create [`TypeList`](https://go.dev/pkg/go/types#TypeList) and [`TypeParamList`](https://go.dev/pkg/go/types#TypeParamList) instances from slices of their respective element types.

The new [`Scope.Objects`](https://go.dev/pkg/go/types#Scope.Objects) method returns the sequence of [`Object`](https://go.dev/pkg/go/types#Object)s in the [`Scope`](https://go.dev/pkg/go/types#Scope).

#### [`log/slog`](https://go.dev/pkg/log/slog/)

Previously, direct calls to [`Handler.WithGroup`](https://go.dev/pkg/log/slog#Handler.WithGroup) that passed `""`, including those inside [`MultiHandler`](https://go.dev/pkg/log/slog#MultiHandler), would erroneously insert a group with name `""` instead of doing nothing. This bug is now fixed.

#### [`maps`](https://go.dev/pkg/maps/)

The new [`Grow`](https://go.dev/pkg/maps#Grow) function increases the capacity of an existing map so that a known number of additional entries can be added without repeated incremental growth, for example before a [`Copy`](https://go.dev/pkg/maps#Copy) into a map that cannot be replaced.

#### [`math`](https://go.dev/pkg/math/)

The new [`FMA32`](https://go.dev/pkg/math#FMA32) function computes `x*y + z` for `float32` values with only one rounding. It uses a hardware fused multiply-add instruction where available.

#### [`mime/multipart`](https://go.dev/pkg/mime/multipart/)

The new [`Reader.ReadFormWithLimits`](https://go.dev/pkg/mime/multipart#Reader.ReadFormWithLimits) method permits specifying additional limits on the memory and disk usage of parsed forms.

#### [`net`](https://go.dev/pkg/net/)

The [`IPMask`](https://go.dev/pkg/net#IPMask), and [`HardwareAddr`](https://go.dev/pkg/net#HardwareAddr) types each now implement a [`encoding.TextUnmarshaler`](https://go.dev/pkg/encoding#TextUnmarshaler) method. This method will recognize the current marshaling of those types, as well as a planned future marshaling format. The future marshaling format will be readable in JSON format, unlike the current format which is a base64 encoding. The future marshaling format will become the default in Go 1.30. This is being done as a two-step process so that JSON generated by this release of Go can still be read by earlier releases of Go.

The unused [`DNSConfigError`](https://go.dev/pkg/net#DNSConfigError) type is deprecated.

#### [`net/http`](https://go.dev/pkg/net/http/)

The new [`HTTP2Config.EnableConnectProtocol`](https://go.dev/pkg/net/http#HTTP2Config.EnableConnectProtocol) field enables support for the Extended CONNECT protocol defined in [RFC 8441](https://www.rfc-editor.org/rfc/rfc8441). When enabled, HTTP/2 servers advertise support for Extended CONNECT requests.

The new method [`Server.HandleRequest`](https://go.dev/pkg/net/http#Server.HandleRequest) handles a request as if it was received by the server.

The long-deprecated [`Transport.CancelRequest`](https://go.dev/pkg/net/http#Transport.CancelRequest) now does nothing. Use [`NewRequestWithContext`](https://go.dev/pkg/net/http#NewRequestWithContext) (available since Go 1.13) to create a cancellable request. The previous behavior can be restored with the `httptransportcancelrequest=1` `GODEBUG` setting.

[`ProxyFromEnvironment`](https://go.dev/pkg/net/http#ProxyFromEnvironment) now prioritizes lowercase proxy environment variables (`http_proxy`, `https_proxy`, and `no_proxy`) over the uppercase versions if both are set to different values. This change also affects default proxy lookups in [`DefaultTransport`](https://go.dev/pkg/net/http#DefaultTransport) and [`DefaultClient`](https://go.dev/pkg/net/http#DefaultClient) by extension.

The new [`MethodQuery`](https://go.dev/pkg/net/http#MethodQuery) constant represents the HTTP QUERY method defined in [RFC 10008](https://www.rfc-editor.org/rfc/rfc10008).

The HTTP/2 server now lets a connection’s serve goroutine exit while the connection has nothing to do, restarting it on demand. This reduces memory usage for servers with many idle connections or many handlers idling mid-response (such as long polls).

[`Server`](https://go.dev/pkg/net/http#Server) now permits setting limits on the size of parsed data. These limits apply to all [`Request`](https://go.dev/pkg/net/http#Request)s originating from the server.

- [`Server.QueryLimits`](https://go.dev/pkg/net/http#Server.QueryLimits) limits URL query parameters.
- [`Server.PostFormLimits`](https://go.dev/pkg/net/http#Server.PostFormLimits) limits `application/x-www-form-urlencoded` forms (post forms).
- [`Server.MultipartFormLimits`](https://go.dev/pkg/net/http#Server.MultipartFormLimits) limits `multipart/form-data` forms (multipart forms).

The existing [`Request.ParseForm`](https://go.dev/pkg/net/http#Request.ParseForm) and [`Request.FormValue`](https://go.dev/pkg/net/http#Request.FormValue) methods blend URL query parameters, post form values, and multipart forms. [`Request`](https://go.dev/pkg/net/http#Request) now provides ways to parse and access URL query parameters and form data distinctly:

- The new [`Request.Query`](https://go.dev/pkg/net/http#Request.Query) field contains URL query parameters, and the existing [`Request.PostForm`](https://go.dev/pkg/net/http#Request.PostForm) field contains form values.
- The new [`Request.QueryValue`](https://go.dev/pkg/net/http#Request.QueryValue) method returns a named URL query parameter, and the existing [`Request.PostFormValue`](https://go.dev/pkg/net/http#Request.PostFormValue) method returns a named form value.
- The new [`Request.ParseQuery`](https://go.dev/pkg/net/http#Request.ParseQuery) method parses URL query parameters.
- The new [`Request.ParsePostForm`](https://go.dev/pkg/net/http#Request.ParsePostForm) method parses form values.

The new [`Server.DisableImplicitMultipartForm`](https://go.dev/pkg/net/http#Server.DisableImplicitMultipartForm) field permits clearly distinguishing between post forms and multipart forms. When set, [`Request`](https://go.dev/pkg/net/http#Request)s originating from a server will only parse multipart forms in methods which explicitly operate on multipart forms. In particular, [`Request.FormValue`](https://go.dev/pkg/net/http#Request.FormValue) and [`Request.PostFormValue`](https://go.dev/pkg/net/http#Request.PostFormValue) will not parse multipart forms, and multipart form parsing will not populate [`Request.PostForm`](https://go.dev/pkg/net/http#Request.PostForm).

In addition, new [`Request`](https://go.dev/pkg/net/http#Request) methods permit limiting the size of parsed data (superseding the server limits when present):

- [`Request.ParseQueryWithLimits`](https://go.dev/pkg/net/http#Request.ParseQueryWithLimits)
- [`Request.ParsePostFormWithLimits`](https://go.dev/pkg/net/http#Request.ParsePostFormWithLimits)
- [`Request.ParseMultipartFormWithLimits`](https://go.dev/pkg/net/http#Request.ParseMultipartFormWithLimits)

[`Transport`](https://go.dev/pkg/net/http#Transport) uses an entirely rewritten connection pool, which manages HTTP/1 and HTTP/2 connections in a single pool.

Transport connection limits now consistently apply to all connections: [`Transport.MaxIdleConns`](https://go.dev/pkg/net/http#Transport.MaxIdleConns), [`Transport.MaxIdleConnsPerHost`](https://go.dev/pkg/net/http#Transport.MaxIdleConnsPerHost), and [`Transport.MaxConnsPerHost`](https://go.dev/pkg/net/http#Transport.MaxConnsPerHost) all apply to the combined total of HTTP/1 and HTTP/2 connections. Previously, these limits were applied inconsistently or not at all to HTTP/2 connections.

Concurrent requests to the same host now coalesce onto a single dial when HTTP/2 is enabled. If HTTP/2 is negotiated, the requests will share the new connection.

#### [`net/url`](https://go.dev/pkg/net/url/)

The new [`MustParse`](https://go.dev/pkg/net/url#MustParse) function returns the parsed [`URL`](https://go.dev/pkg/net/url#URL) or panics on error. It can simplify some common uses of [`Parse`](https://go.dev/pkg/net/url#Parse). For instance, initializing variables with valid URL string constants.

The new [`ParseQueryWithLimits`](https://go.dev/pkg/net/url#ParseQueryWithLimits) function permits specifying a limit on the number of parsed query values.

#### [`reflect`](https://go.dev/pkg/reflect/)

[`Value.Interface`](https://go.dev/pkg/reflect#Value.Interface), [`TypeAssert`](https://go.dev/pkg/reflect#TypeAssert), and [`Value.Convert`](https://go.dev/pkg/reflect#Value.Convert) now panic for a type that contains [`runtime/cgo.Incomplete`](https://go.dev/pkg/runtime/cgo#Incomplete), such as a C struct type that is declared but not defined, and [`Value.CanInterface`](https://go.dev/pkg/reflect#Value.CanInterface) and [`Value.CanConvert`](https://go.dev/pkg/reflect#Value.CanConvert) report false. Go does not necessarily have complete size or layout information for these types, so values of them must not be allocated or copied by Go, and each of these operations makes a copy. For the same reason, [`Value.Call`](https://go.dev/pkg/reflect#Value.Call) and [`MakeFunc`](https://go.dev/pkg/reflect#MakeFunc) panic for a function type with a parameter or result of such a type. In-place operations, such as [`Value.Set`](https://go.dev/pkg/reflect#Value.Set), [`Value.SetZero`](https://go.dev/pkg/reflect#Value.SetZero), [`Value.Field`](https://go.dev/pkg/reflect#Value.Field), and [`Value.Addr`](https://go.dev/pkg/reflect#Value.Addr), are unchanged, as are [`Zero`](https://go.dev/pkg/reflect#Zero) and all operations on pointers to such values.

[`Type.CanSeq`](https://go.dev/pkg/reflect#Type.CanSeq) now reports false for send-only channel types, since [`Value.Seq`](https://go.dev/pkg/reflect#Value.Seq) panics when it tries to receive from such a channel.

#### [`regexp`](https://go.dev/pkg/regexp/)

New [`Regexp.All`](https://go.dev/pkg/regexp#Regexp.All), [`Regexp.AllIndex`](https://go.dev/pkg/regexp#Regexp.AllIndex), [`Regexp.AllString`](https://go.dev/pkg/regexp#Regexp.AllString), [`Regexp.AllStringIndex`](https://go.dev/pkg/regexp#Regexp.AllStringIndex), [`Regexp.AllStringSubmatch`](https://go.dev/pkg/regexp#Regexp.AllStringSubmatch), [`Regexp.AllStringSubmatchIndex`](https://go.dev/pkg/regexp#Regexp.AllStringSubmatchIndex), [`Regexp.AllSubmatch`](https://go.dev/pkg/regexp#Regexp.AllSubmatch), and [`Regexp.AllSubmatchIndex`](https://go.dev/pkg/regexp#Regexp.AllSubmatchIndex) iterator methods on [`Regexp`](https://go.dev/pkg/regexp#Regexp) allow incremental matching of the input.

The new [`Regexp.SplitSeq`](https://go.dev/pkg/regexp#Regexp.SplitSeq) method iterates over the results of splitting the input with the regular expression.

#### [`runtime/secret`](https://go.dev/pkg/runtime/secret/)

The experimental [`runtime/secret`](https://go.dev/pkg/runtime/secret) package (enabled with `GOEXPERIMENT=runtimesecret`) now supports `linux/loong64`.

#### [`strconv`](https://go.dev/pkg/strconv/)

When [`Unquote`](https://go.dev/pkg/strconv#Unquote) is applied to a string containing a single-quoted rune literal, it now correctly returns the rune’s UTF-8 encoding, even when the literal uses a hexadecimal or octal escape, as in ``Unquote(`'\xff'`)``. (Previously it would return a string whose sole byte had the same numeric value as the rune, which is incorrect for non-ASCII.)

#### [`sync`](https://go.dev/pkg/sync/)

The new [`Counter`](https://go.dev/pkg/sync#Counter) type is a sharded counter of `int64`, `uint64`, or `float64` values that is optimized for frequent concurrent updates ([`Add`](https://go.dev/pkg/sync#Counter.Add)) and infrequent reads ([`Value`](https://go.dev/pkg/sync#Counter.Value)). Updates are spread across per-processor shards, so `Add` remains fast even when many goroutines update the same counter, while `Value` sums the shards and takes time proportional to `GOMAXPROCS`. The zero value of a `Counter` is ready to use.

#### [`syscall`](https://go.dev/pkg/syscall/)

On Linux, [`SysProcAttr`](https://go.dev/pkg/syscall#SysProcAttr) has new fields to support enforcement of Landlock policies (`UseLandlock`, `LandlockFD`, and `LandlockFlags`) and the `PR_SET_NO_NEW_PRIVS` flag for newly spawned subprocesses.

On Windows, [`SysProcAttr`](https://go.dev/pkg/syscall#SysProcAttr) has several new fields to support additional process creation features: `Jobs` (`[]Handle`) specifies a list of job object handles to associate with the new process, `Console` (`Handle`) specifies a console handle to connect to the process, `Desktop` (`string`) specifies the name of the desktop on which the process will start, and `AppContainer` (`*AppContainer`) specifies a pointer to a new [`AppContainer`](https://go.dev/pkg/syscall#AppContainer) struct to create the process within an AppContainer using the provided SID and capabilities.

#### [`testing/fstest`](https://go.dev/pkg/testing/fstest/)

The `ReadAt` methods of files returned by [`testing/fstest.MapFS.Open`](https://go.dev/pkg/testing/fstest#MapFS.Open) now return [`io.EOF`](https://go.dev/pkg/io#EOF) when called with an offset at or beyond the end of the file, as required by [`io.ReaderAt`](https://go.dev/pkg/io#ReaderAt).

#### [`testing/synctest`](https://go.dev/pkg/testing/synctest/)

The new [`Subtest`](https://go.dev/pkg/testing/synctest#Subtest) convenience function combines [`testing.T.Run`](https://go.dev/pkg/testing#T.Run) and [`testing/synctest.Test`](https://go.dev/pkg/testing/synctest#Test).

#### [`time`](https://go.dev/pkg/time/)

[`Parse`](https://go.dev/pkg/time#Parse) and [`ParseInLocation`](https://go.dev/pkg/time#ParseInLocation) now accept a numeric time zone abbreviation with minutes, such as `"+0530"`, where the layout has a zone abbreviation (`MST`). A numeric abbreviation that the location does not define now gets the offset it denotes rather than a zero offset. Numeric abbreviations with three or more than four digits are no longer accepted.

On Windows, the monotonic clock used by [`Now`](https://go.dev/pkg/time#Now) now has a resolution of 100 nanoseconds. Previously, its resolution was on the order of milliseconds. This improves the precision of elapsed-time measurements, such as those made with [`Since`](https://go.dev/pkg/time#Since).

## Ports

### AIX

The aix/ppc64 port (`GOOS=aix GOARCH=ppc64`) has been marked [broken](https://go.dev/wiki/PortingPolicy#broken-ports). See [issue 83648](https://go.dev/issue/83648) for details.

### Darwin

Go 1.28 is the last release that will run on macOS 13 Ventura. Go 1.29 will require macOS 14 Sonoma or later.

### OpenBSD

The `openbsd/amd64` port now supports the PIE build mode (`-buildmode=pie`).

### WebAssembly

A fully 32-bit implementation of the WebAssembly port has been added under `GOARCH=wasm32` on `GOOS=wasip1`. This is similar to `GOARCH=wasm`, except that pointers and `int` are 32-bit, providing better interoperability with the host. Compared to `GOARCH=wasm`, this port is expected to use a smaller amount of the linear memory.

For `GOARCH=wasm`, the `GOWASM` environment variable now accepts a new value, `stackswitch`. When the `GOWASM=stackswitch` feature flag is set at build time, the runtime uses experimental WebAssembly [stack switching](https://github.com/WebAssembly/stack-switching) continuations to switch goroutines instead of unwinding and rewinding the WebAssembly stack. This allows the compiler to generate structured control flow, resulting in some initial general performance optimizations. Binaries are about 7% smaller and most code runs faster.

See the [WebAssembly wiki page](https://go.dev/wiki/WebAssembly) for supported engines, versions, platforms, and flags. See [issue 81963](https://go.dev/issue/81963) for details and to provide feedback.

Special thanks to Ezra Cooper at the University of Edinburgh for contributing to the design and implementation of this work.

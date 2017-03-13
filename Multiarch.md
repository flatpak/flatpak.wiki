Certain 64-bit applications may include and execute 32-bit programs, therefore needing a mixed “multiarch” userland. By default the [sandbox](Sandbox) disallows running 32-bit programs; the restriction can be lifted by finishing the build with `--allow=multiarch`. While **it is recommended to avoid packaging together mixed 64-bit and 32-bit binaries**, this might not always be possible when:

- The application uses binaries originally not built with the application (e.g. downloaded from the network, or supplied by the user), which might be 32-bit.
- The application is 64-bit, and it uses 32-bit binaries for which the source code is not available.

Using `--allow=multiarch` is strongly discouraged, and should be avoided whenever possible: it is preferred to build applications from source, or to avoid mixing binaries.


# Providing a 32-bit userland

Trying to execute 32-bit binaries works normally when using `--allow=multiarch`: the kernel will check the value of the `PT_INTERP` entry in the [ELF program header](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format#Program_header), which contains the path to the interpreter used to load the program. This typically contains a platform-dependent string with the path of the dynamic linker:

| Architecture | Typical Values |
|:------------:|:---------------|
| x86          | `/lib/ld-linux.so.2` |
| ARM          | `/lib/ld-linux.so.3`, `/lib/ld-linux-armhf.so.3` |

The dynamic linker will, among other things, read the `DT_NEEDED` entries from the dynamic tags ELF section, locate the libraries (shared objects) listed, load them, and relocate them to make their code usable by the program being loaded. Flatpak itself makes no effort at providing either, and it is up to packagers to provide the needed files at suitable locations.

Also, note that in general the readily available [runtimes and SDKs](Examples#runtimes-and-sdks) *do not* include any support for mixed binaries, and if you want to use these your only option is [bundling the needed files with your application](#bundled-32-bit-runtime).


## Bundled 32-bit runtime

- *TODO*

## Mixed runtime

- *TODO*

## 64-bit ready runtime

- *TODO*
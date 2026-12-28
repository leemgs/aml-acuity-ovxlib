<p align="center">
  <img src="assets/repo-logo.svg" alt="aml-acuity-ovxlib logo" width="100%">
</p>


## aml-acuity-ovxlib
* https://www.khadas.com/post/npu-toolkit-v6-4-0-10-for-vim3---vim3l-released
* http://www.mediafire.com/file/fm9gf6sq8mzs256/aml_npu_sdk_6.4.0.10.7z/file

Prebuilt **Acuity OpenVX library** (`libovxlib.so`, "Amlogic Acuity OpenVX
Library") from the Amlogic / VeriSilicon NPU SDK 6.4.0.10 (Khadas VIM3 /
VIM3L), packaged with CMake and an RPM spec so it can be installed together
with its headers and a pkg-config file. The headers report ovxlib version
1.1.18 (`include/vsi_nn_version.h`). It depends on
`aml-npu-sdk` for the OpenVX driver
libraries. There is no source code to compile: the library is a binary blob.

## Directory structure

```
.
├── CMakeLists.txt              # install rules + pkg-config generation
├── aml-acuity-ovxlib.pc.in     # pkg-config template (Requires: aml-npu-sdk)
├── include/                    # vsi_nn_*.h public API (graph, node, tensor, ops, ...)
│   ├── ops/                    #   per-operation headers (vsi_nn_op_*.h)
│   ├── interface/ops.def, internal/internal_ops.def, custom/custom_ops.def
│   ├── kernel/, libnnext/, cpu_backend/, quantization/, post/, platform/, utils/, client/, pycc/
│   └── jpeglib.h, jconfig.h, jmorecfg.h
├── lib32/libovxlib.so          # 32-bit ARM
├── lib64/libovxlib.so          # 64-bit ARM (aarch64)
├── packaging/                  # aml-acuity-ovxlib.spec (Tizen RPM), aml-acuity-ovxlib.manifest
└── LICENSE                     # GPL-2.0
```

## Requirements

* CMake 2.8 or later
* `aml-npu-sdk` installed (runtime and pkg-config dependency)
* An Amlogic board with the VeriSilicon NPU to run applications

## Build / install

```bash
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr          # add -DARCH=arm to install lib32/ instead of lib64/
make install
pkg-config --libs --cflags aml-acuity-ovxlib
```

What gets installed:

* `lib64/libovxlib.so` (or `lib32/libovxlib.so` when `ARCH` is `arm`) → `${LIBDIR}`
* every `*.h` and `*.def` under `include/` → `${INCDIR}`
* `aml-acuity-ovxlib.pc` → `${PCDIR}`

### RPM (Tizen) package

`packaging/aml-acuity-ovxlib.spec` builds `aml-acuity-ovxlib` and
`aml-acuity-ovxlib-devel` for `%{arm}` and `aarch64`. It installs the headers
into `%{_includedir}/ovx` and requires `aml-npu-sdk`. Build it with your usual
Tizen/RPM tooling from a `%{name}-%{version}.tar.gz` source tarball of this tree.

## Configuration

CMake variables (all optional): `CMAKE_INSTALL_PREFIX`, `ARCH`, `FULLVER`,
`BINDIR`, `LIBDIR`, `PCDIR`, `INCDIR`. Defaults: `LIBDIR=${prefix}/lib`,
`PCDIR=${prefix}/lib/pkgconfig`, `INCDIR=${prefix}/include/aml-acuity-ovxlib`,
`FULLVER=6.4.0.10`.

## Tests

There are no tests. `cmake ..` followed by `make install DESTDIR=<dir>`
installs the library, headers and `.pc` file as listed above.

## License

GPL-2.0 (see `LICENSE`; the spec also declares `GPLv2`). The prebuilt binary
and headers come from the vendor SDK.

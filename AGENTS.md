# AGENTS.md

## Cursor Cloud specific instructions

This is a **C++ SDK** (SSP — Simple Stream Protocol) for Z CAM cameras. It ships pre-compiled shared libraries and headers; there is no build system (no CMake, Makefile, or package manager).

### System dependencies

- `build-essential` (g++ 13+)
- `libuv1-dev` (libuv headers and runtime — libuv is **not** statically linked into `libssp.so`)

### Building the example

```bash
g++ -std=c++11 -D_GLIBCXX_USE_CXX11_ABI=0 -include string \
    -I include example/libssp_test.cpp \
    -L lib/linux_x64 -lssp -luv -lpthread \
    -o libssp_test
```

**Key gotchas:**

1. **ABI mismatch:** The pre-compiled `libssp.so` uses the pre-C++11 `std::string` ABI. You **must** compile with `-D_GLIBCXX_USE_CXX11_ABI=0`. The example source sets `_GLIBCXX_USE_CXX11_ABI 1` which is wrong for modern GCC — override it from the command line.
2. **Missing `<string>` include:** The example omits `#include <string>` (it was transitively included on MSVC). Use `-include string` on the command line.
3. **SONAME mismatch:** The library file is `libssp.so` but its SONAME is `liblibssp.so`. A symlink `liblibssp.so -> libssp.so` must exist in `lib/linux_x64/` for runtime loading.

### Running

```bash
LD_LIBRARY_PATH=lib/linux_x64 ./libssp_test
```

The example connects to a Z CAM camera at `192.168.9.86:9999`. Without a physical camera (or mock SSP server) on the network, the program will connect, receive no stream data, and loop indefinitely.

### Testing

There are no automated tests in this repository. Verification is done by compiling the example and confirming it loads the library and initializes the SSP client at runtime.

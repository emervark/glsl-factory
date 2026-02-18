# CLAUDE.md — glsl-factory

## Project Overview

**glsl-factory** is a minimal C application that loads and displays GLSL shader programs in a window. It renders a fullscreen quad and continuously drives the fragment shader with two uniforms (`resolution` and `time`), making it a live viewer/sandbox for fragment shader effects. The codebase is deliberately small: ~300 lines of C spread across three modules.

## Repository Structure

```
glsl-factory/
├── CMakeLists.txt          # Top-level CMake build (delegates to src/)
├── Makefile                # Alternative GNU Make build
├── tools.h                 # Stub header (only smalloc); real header is src/tools.h
├── src/
│   ├── CMakeLists.txt      # (empty – source discovery is in the root CMakeLists)
│   ├── glsl-factory.c      # main() — entry point
│   ├── renderer.c / .h     # SDL + OpenGL window, main loop, FPS display
│   ├── shader.c   / .h     # .shader file parser, GLSL compilation, uniform binding
│   ├── tools.c    / .h     # Utility functions (alloc, file I/O, string ops, timer)
│   └── include/
│       └── gl3.h           # OpenGL 3 core-profile function prototypes
└── shaders/
    ├── default.v.glsl      # Shared default vertex shader (passthrough)
    ├── mandelbulb/         # Raymarched 3-D Mandelbulb fractal
    │   ├── description.shader
    │   └── f.glsl
    ├── ribbon/             # 'To The Road Of Ribbon' demoscene raymarcher
    │   ├── ribbon.shader
    │   └── ribbon.f.glsl
    └── irr310/             # Collection: sky, plasma, bubble (w/ geometry shader),
        ├── sky.shader      #   hello-gl, propeller
        ├── *.v.glsl / *.f.glsl / *.g.glsl
        └── …
```

## Build Systems

Two equivalent build systems are present; prefer **Make** for quick iteration.

### GNU Make (recommended)

```sh
make          # build → produces ./glsl-factory
make clean    # remove .o files
make mrproper # clean + remove binary
```

Compiler flags: `-W -Wall -pedantic -g`
Linker flags: `-lSDL -lGL -lGLU`

### CMake

```sh
mkdir build && cd build
cmake ..
make
# binary output: <repo-root>/build/exe
```

## Dependencies

| Library | Purpose |
|---------|---------|
| SDL 1.x | Window creation, event loop, OpenGL context (`-lSDL`) |
| OpenGL  | Rendering (`-lGL`) |
| GLU     | `gluErrorString` for GL error reporting (`-lGLU`) |

The project targets SDL **1.x** (not SDL2) — APIs such as `SDL_SetVideoMode`, `SDL_Flip`, and `SDL_GL_SwapBuffers` are SDL1 calls.

## Running

```sh
./glsl-factory path/to/shader.shader
```

Exactly one argument is required: the path to a `.shader` description file. The path may be absolute or relative to the working directory.

**Keyboard controls at runtime:**

| Key    | Action |
|--------|--------|
| Escape | Quit |
| F5     | Hot-reload shaders from disk (recompiles without restart) |

## The `.shader` Description File Format

A `.shader` file is a simple key-value config (INI-like). Lines beginning with `#` are comments. Path values are **relative to the directory containing the `.shader` file**.

```ini
# Shader factory config file
vertexShader.path=my_vert.v.glsl
geometryShader.path=my_geom.g.glsl   # optional
fragmentShader.path=my_frag.f.glsl
```

- `vertexShader.path` and `fragmentShader.path` are required for a usable program.
- `geometryShader.path` is optional; omit the line entirely if not needed.
- Lines longer than ~400 characters trigger a warning; 500-character buffer is the hard limit.

## GLSL Uniforms Provided by the Engine

Every shader program automatically receives:

| Uniform | Type | Value |
|---------|------|-------|
| `resolution` | `vec2` | Viewport size in pixels — currently hardcoded to `(320.0, 240.0)` |
| `time` | `float` | Elapsed time in **seconds** (monotonic clock, millisecond precision) |

Fragment shaders should declare these as:

```glsl
uniform vec2  resolution;
uniform float time;
```

The default vertex shader (`shaders/default.v.glsl`) is a minimal passthrough that forwards position and color; most example shaders use `gl_FragCoord.xy / resolution.xy` to produce normalised UV coordinates in the fragment stage.

## Module Reference

### `src/glsl-factory.c` — Entry Point

Minimal `main()`: validates the single CLI argument, then calls `renderer_init`, `shader_init`, `shader_load`, `renderer_bindShader`, `renderer_run`, and cleans up. No logic of its own.

### `src/renderer.c` — Renderer

- `renderer_init`: opens a 320×240 SDL/OpenGL window.
- `renderer_run`: main event loop — polls SDL events, calls `drawScene`, tracks FPS (printed to stdout every 5 s).
- `drawScene`: clears the colour buffer, activates the shader program, sets uniforms via `shader_setUniforms`, draws a single fullscreen quad with `GL_QUADS` using legacy `glBegin`/`glEnd`, then swaps buffers.
- `renderer_bindShader`: cross-links `Renderer ↔ Shader` pointers (each holds a reference to the other).
- `renderer_destroy`: calls `SDL_Quit`.

### `src/shader.c` — Shader Manager

- `shader_init`: zero-initialises the `Shader` struct.
- `shader_load`: parses a `.shader` file, resolves relative paths against its parent directory, calls `createShaderProgram`.
- `shader_reload`: destroys then recreates the GL program (used by F5).
- `shader_setUniforms`: writes `resolution` and `time` uniforms to the active program.
- `createShaderProgram` (static): creates and links vertex + optional geometry + fragment shaders. Prints compile/link logs to stdout on failure.
- `createShader` (static): compiles a single shader stage; dumps source to stdout for debugging.

Uniform locations are stored in file-scope statics (`uniform_resolution`, `uniform_time`).

### `src/tools.c` — Utilities

| Function | Notes |
|----------|-------|
| `smalloc(size)` | `malloc` with abort-on-null |
| `loadFile(path)` | Reads entire file into a heap buffer; **caller must `free`** |
| `substr(string, from)` | Returns heap-allocated substring from offset `from`; **caller must `free`** |
| `string_cat(first, second)` | Concatenates two strings into a new heap buffer; **caller must `free`** |
| `millitime()` | Returns `CLOCK_MONOTONIC` time in milliseconds (`long`) |
| `checkGLError(context)` | Calls `glGetError`; prints to `stderr` if non-zero |

## Code Conventions

- **C standard**: C89-compatible style throughout (`-pedantic` enforced). Variable declarations appear at the top of blocks.
- **Naming**: `module_function` pattern (e.g., `renderer_init`, `shader_load`, `shaderParam_destroy`). Struct types use `typedef struct Foo Foo` with forward declarations between mutually-dependent headers.
- **Memory**: heap-allocated return values are documented with `/* Free the returned buffer */` in the header. All allocations go through `smalloc`; OOM causes `exit(1)`.
- **Error handling**: failures are printed to `stdout` (compile logs) or `stderr` (GL errors) and execution continues where possible (e.g., shader load failure leaves `shader->loaded = 0` and rendering silently skips the program).
- **File-scope statics**: internal helpers and mutable state (e.g., `frameCount`, `uniform_*` locations) are `static` at file scope.
- **No external headers at repo root**: `tools.h` at the root is a leftover stub. Canonical headers live in `src/`.

## Adding a New Shader

1. Create a directory under `shaders/` (e.g., `shaders/myeffect/`).
2. Write a fragment shader `myeffect.f.glsl` that declares `uniform vec2 resolution; uniform float time;` and writes to `gl_FragColor`.
3. Either reuse `../default.v.glsl` as the vertex shader or write a custom one.
4. Create `myeffect.shader`:
   ```ini
   # Shader factory config file
   vertexShader.path=../default.v.glsl
   fragmentShader.path=myeffect.f.glsl
   ```
5. Run: `./glsl-factory shaders/myeffect/myeffect.shader`

## Known Limitations / Gotchas

- **SDL 1.x only**: attempts to link against SDL2 will fail due to incompatible API.
- **Window size is hardcoded**: 320×240 in `renderer_init`; change `XResolution`/`YResolution` there and rebuild.
- **Legacy OpenGL**: uses `glBegin`/`glEnd`, `gl_ModelViewProjectionMatrix`, and `gl_FragColor` — not compatible with a core-profile context without compatibility extension support.
- **Line buffer limit**: `.shader` parser uses a 500-character line buffer; longer lines are silently truncated.
- **`shader->paramList` is never populated**: the `ShaderParam` machinery exists in `shader.h` but nothing calls `shader_addParam`-style functions; the list stays empty.
- **Shader description path must contain a `/`**: `shader_load` does `strrchr(basePath, '/')` without a null check — passing a bare filename (no directory component) will crash.

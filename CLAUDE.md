# CLAUDE.md — glsl-factory

## Project Overview

**glsl-factory** is a lightweight real-time GLSL shader visualization tool written in C. It opens an OpenGL window, renders a fullscreen quad, and drives it with user-supplied GLSL shaders. Primary use cases are shader prototyping and demoscene development.

### Key features
- Loads vertex, geometry (optional), and fragment shaders from a `.shader` descriptor file
- Hot-reloads shaders at runtime (press **F5**)
- Exposes built-in uniforms: `resolution` (vec2) and `time` (float)
- Reports shader compilation errors to stdout
- Prints FPS to stdout every 5 seconds

---

## Repository Structure

```
glsl-factory/
├── CMakeLists.txt          # CMake build (outputs to build/, executable named "exe")
├── Makefile                # GNU Make build (outputs executable "glsl-factory")
├── tools.h                 # Stub header re-exporting src/tools.h
├── src/
│   ├── glsl-factory.c      # main() — argument parsing and init/teardown orchestration
│   ├── renderer.c/h        # SDL window, OpenGL context, render loop, event handling
│   ├── shader.c/h          # Shader loading, compilation, linking, uniform binding
│   ├── tools.c/h           # Utility functions (file I/O, string helpers, timing)
│   └── include/
│       └── gl3.h           # OpenGL 3.0+ header
└── shaders/
    ├── default.v.glsl      # Minimal pass-through vertex shader
    ├── irr310/             # Irrlicht 3.10 sample shaders
    │   ├── bubble.{f,g,v}.glsl
    │   ├── hello-gl.{f,v}.glsl
    │   ├── plasma.{f,v}.glsl
    │   ├── propeller.{f,v}.glsl
    │   ├── sky.{f,g,v}.glsl / sky-gl.f.glsl
    │   └── sky.shader      # Descriptor referencing the sky shaders
    ├── mandelbulb/
    │   ├── description.shader
    │   └── f.glsl
    └── ribbon/
        ├── ribbon.shader
        └── ribbon.f.glsl
```

---

## Building

### With GNU Make (recommended for development)

```bash
make        # produces ./glsl-factory
make clean  # removes .o files
make mrproper  # removes .o files and executable
```

Compiler: GCC with `-W -Wall -pedantic -g`
Linker: `-lSDL -lGL -lGLU`

### With CMake

```bash
mkdir build && cd build
cmake ..
make        # produces ./build/exe
```

### Runtime dependencies

- SDL (libSDL)
- OpenGL / GLU

---

## Running

```bash
./glsl-factory shaders/ribbon/ribbon.shader
```

The sole argument is a path to a `.shader` descriptor file.

### Key bindings

| Key | Action |
|-----|--------|
| **ESC** | Quit |
| **F5** | Reload shaders from disk |

---

## Shader Descriptor Format (`.shader` files)

A plain-text file with key=value pairs. Lines starting with `#` are comments.

```
# My shader description
vertexShader.path=relative/path/to/vertex.glsl
geometryShader.path=relative/path/to/geometry.glsl   # optional
fragmentShader.path=relative/path/to/fragment.glsl
```

Paths are resolved **relative to the descriptor file's directory**, not the working directory.

---

## Automatic Uniforms

The renderer sets these uniforms on every frame. Declare them in your shaders to use them:

```glsl
uniform vec2 resolution;   // viewport width and height in pixels
uniform float time;        // elapsed time in milliseconds (CLOCK_MONOTONIC)
```

---

## Source Code Conventions

### Language and style
- Pure C (not C++); compile with GCC
- Snake_case for all function and variable names: `shader_init()`, `renderer_run()`
- Module prefix pattern: each source file owns a namespace prefix (`shader_*`, `renderer_*`, `tools_*`)
- Header guards: `#ifndef FILE_H` / `#define FILE_H` / `#endif`
- Block comments `/* … */` and line comments `//` both used
- Constants in uppercase (e.g. `PI`)

### Memory management
- Always use `smalloc()` (src/tools.c) instead of `malloc()` — it exits on failure
- Callers are responsible for freeing memory returned by `loadFile()` and `substr()`
- No reference counting or GC; ownership is manually tracked

### Error handling
- Shader compilation/link errors are printed to stdout and logged; execution continues where possible
- `checkGLError()` (tools.c) should be called after GL operations during development
- Fatal errors (bad arguments, init failure) call `exit(1)`

### GLSL conventions
- `#version` directive should be declared at the top of each shader file
- Use `gl_FragCoord` and the `resolution` uniform to compute normalized UV coordinates
- Geometry shaders are optional; omit `geometryShader.path` if not needed

---

## Data Flow

### Startup

```
main(argc, argv)
  └─ renderer_init()          # create SDL window + OpenGL context (320×240)
  └─ shader_init()            # zero-initialize shader state
  └─ shader_load(path)        # parse descriptor → compile → link program
  └─ renderer_bindShader()    # store program handle in renderer
  └─ renderer_run()           # enter render loop (blocks until quit)
  └─ shader_destroy()
  └─ renderer_destroy()
```

### Render loop (renderer_run)

```
while running:
  poll SDL events
    SDL_QUIT / ESC → running = false
    F5             → shader_reload() (re-runs shader_load with same path)
  drawScene():
    glClear()
    glUseProgram(shaderProgram)
    shader_setUniforms(resolution, time)
    render quad (4 vertices with colors)
    glUseProgram(0)
    SDL_GL_SwapBuffers()
  updateFps() → print every 5 s
```

### Shader loading (shader_load)

```
parse .shader file line by line
  extract vertexShader.path, fragmentShader.path, geometryShader.path
resolve paths relative to descriptor directory
createShaderProgram():
  glCreateProgram()
  for each shader stage:
    loadFile() → source string
    glCreateShader() / glShaderSource() / glCompileShader()
    check GL_COMPILE_STATUS; print log on error
    glAttachShader()
  glLinkProgram() / glValidateProgram()
  glGetUniformLocation() for "time" and "resolution" → cache in statics
```

---

## Adding a New Shader

1. Create a directory under `shaders/` (e.g. `shaders/myeffect/`)
2. Write your GLSL files (`.v.glsl` for vertex, `.f.glsl` for fragment, `.g.glsl` for geometry)
3. Create a descriptor file `myeffect.shader`:
   ```
   vertexShader.path=myeffect.v.glsl
   fragmentShader.path=myeffect.f.glsl
   ```
4. Run with `./glsl-factory shaders/myeffect/myeffect.shader`
5. Edit shaders and press **F5** to hot-reload without restarting

---

## Common Pitfalls

- **Paths in `.shader` files are relative to the descriptor, not CWD.** If you move the descriptor, update paths accordingly.
- **Geometry shader is optional** — only include `geometryShader.path` if you actually have one; the loader handles its absence gracefully.
- **No `#version` → driver defaults** — always declare `#version` to avoid platform-specific behaviour differences.
- **`time` is in milliseconds**, not seconds. Divide by 1000.0 in your shader if you want seconds.
- **Default resolution is 320×240** (hardcoded in renderer.c). The `resolution` uniform reflects the actual window size.

---

## Development Workflow

1. **Build** with `make`
2. **Run** against a sample shader to verify the binary works
3. **Edit** shader source files
4. **Hot-reload** with F5 (no recompilation of C code needed for shader changes)
5. **Recompile** C code with `make` only when changing renderer/shader/tools logic
6. **Clean** with `make clean` or `make mrproper` before committing

There is no test suite. Validation is visual (does it render correctly?) and console-based (are there GL/shader errors in stdout?).

---

## Git Conventions

- Feature branches follow the pattern `claude/<description>-<id>`
- Commit messages are short, imperative, lowercase (e.g. `add reload key`, `fix shader loading`)
- `.gitignore` excludes object files (`*.o`), the compiled binary (`glsl-factory`), and editor backup files (`*~`, `*.c~`, etc.)

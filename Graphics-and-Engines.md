# Graphics and Engines

The standard library has the pieces for a game engine or a tool with a GPU view. This page shows how
they stack and which one to reach for; each layer's API is on its design page.

```
 your engine / editor
 ├─ std::ui ................ immediate-mode UI, docking, plots, node editor, studio look
 ├─ std::ecs, events ....... worlds, components, queries, systems; event bus and router
 ├─ std::math, image, fonts  vectors, matrices, quaternions, colours; PNG/QOI/JPEG; TrueType
 │
 ├─ std::graphics::graph ... render graph: passes declare what they use, the graph does the rest
 │   └─ graph::vulkan ...... its Vulkan backend
 ├─ std::graphics::vulkan .. helpers: device, memory, buffers, images, frames, swapchain,
 │                           bindless descriptors, pipelines
 ├─ std::graphics .......... OpenGL and Vulkan, generated from the Khronos registries
 └─ std::windowing ......... windows, input, GL contexts, Vulkan surfaces (X11)
```

## Which layer?

| You want | Use | Page |
|---|---|---|
| A window and input | `std::windowing` | [Windowing](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/windowing/windowing.md) |
| Raw OpenGL or Vulkan, exactly as the spec has it | `std::graphics::opengl`, `std::graphics::vulkan` (a call your API version lacks is a compile error) | [Graphics APIs](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/graphics/graphics.md) |
| Vulkan without the boilerplate: memory (VMA-style), uploads, frames in flight, a swapchain that recreates itself, bindless textures, pipelines with a cache | the Vulkan helpers | [Vulkan helpers](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/graphics/vulkan.md) |
| A frame made of passes, with barriers, transient memory aliasing, culling and GPU timings done for you | the render graph | [Render graph](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/graphics/render-graph.md) |
| Something drawn without writing a renderer | ready-made renderers | [Renderers](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/graphics/renderers.md) |
| Game state | `std::ecs` | [ECS](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ecs/ecs.md) |
| Decoupled messages between systems | events | [Events](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/events/events.md) |
| Tool UI, editors, debug overlays | `std::ui` | [UI core](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/ui/core.md) and the pages after it |
| A virtual filesystem for assets (mounts, archives, watching for changes) | `std::filesystem` | [Filesystem](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/io/filesystem.md) |
| Game code that reloads while the engine runs | plugins, `std::plugin<I>` | [Dynamic libraries and plugins](https://github.com/Mich-Dich/edax/blob/main/docs/design/stdlib/system/dynamic-libraries.md) |
| One global for a subsystem (renderer, asset manager) | singletons | [Singletons](https://github.com/Mich-Dich/edax/blob/main/docs/design/language/memory/singletons.md) |
| Engine, launcher and plugins sharing an API | module roots | [Projects and Builds](Projects-and-Builds#layout-an-engine-with-a-launcher-and-plugins) |

## Running the examples

| Example | Shows |
|---|---|
| [`example/windowing/`](https://github.com/Mich-Dich/edax/tree/main/example/windowing) | several OpenGL windows in a share group, a Vulkan window, key bindings |
| [`example/render_graph/`](https://github.com/Mich-Dich/edax/tree/main/example/render_graph) | Vulkan helpers + render graph: a compute pass, a draw pass, a culled pass, the plan dump and GPU timings |
| [`example/editor/`](https://github.com/Mich-Dich/edax/tree/main/example/editor) | the UI in the studio look: docking, node graph, inspector, a 3D view |
| `ui_gallery`, `ui_widgets`, `ui_plots` | the UI layers one at a time |

```bash
cmake --build build --target examples
build/example/bin/render_graph            # FRAMES=100 closes it after 100 frames
```

They need an X server and, for Vulkan, a driver:

| Situation | What to install or set |
|---|---|
| No GPU, CI, a VM | `mesa-vulkan-drivers` (lavapipe, a CPU Vulkan driver); `Xvfb :1 & DISPLAY=:1` for a virtual screen |
| Validation messages | `vulkan-validationlayers`, and `vk::device_options{ .validation = true }`: the layer is used when it is installed (the example prints whether it's on) |
| Synchronization validation (missing barriers) | `VK_KHRONOS_VALIDATION_VALIDATE_SYNC=1` |
| Wayland | run under XWayland (`std::windowing` uses X11 today) |

## Coming from a C++ engine

The render graph follows the usual frame-graph design (declare, compile, execute), so concepts carry
over directly: transient vs imported resources, per-pass read/write declarations, culling of passes
without side effects, memory aliasing of transient images. What changes is that a pass function can't hold
references: it captures handles by value (in a 64-byte `std::inline_function`, no allocation), and
the scene comes in through `execute`'s `C&`, a visible, checked borrow. Handles are valid in the
frame that made them, and errors name the pass and the line that declared it. The design page has
the exact rules and the plan dump format.

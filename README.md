# Software Rasterizer

A multithreaded software rasterizer written in C11. I chose this project specifically because i was looking for a challenging project to practice both algorithms and data structures on, and because [AsperTheDog](https://github.com/AsperTheDog) kept recommending me to build one.

<p align="center">
  <img src="docs/images/sponza.png" alt="The Sponza atrium drawn by the rasterizer" width="720">
</p>

<p align="center">
  <b>Sponza (262K triangles): 6.7 ms (149 fps)</b> &nbsp;·&nbsp; <b>Hairball (2.88M triangles): 35.5 ms (28 fps)</b><br>
  <sub>1280×720, 16 threads (8 cores with SMT), Ryzen 7 9800X3D</sub>
</p>

## Features

- **Multithreaded:** the vertex, triangle and raster stages all run on every core
- **Programmable shaders:** vertex and fragment shaders are plain C functions you can edit
- **Perspective correct textures and normals:** textures don't warp on surfaces seen at an angle
- **Back face and frustum culling:** triangles facing away from the camera or fully outside the view are dropped before they reach the raster stage
- **Clipping:** geometry that crosses the camera or goes far off screen is clipped, so it still draws correctly
- **Depth buffer with early depth test:** hidden pixels are rejected before the fragment shader runs
- **Lighting:** half Lambert diffuse from one directional light, with normals that stay correct on rotated or scaled models

## Limitations

- No top-left fill rule, so pixels on an edge shared by two triangles can be drawn twice
- Textures use nearest neighbour sampling only, with no filtering and no mipmaps
- One fixed directional light. No shadows, no specular light
- No transparency or alpha testing
- Linux only: the thread pool uses pthread barriers, which macOS does not have
- The vertex, clip and tile buffers are allocated and freed every frame

## Design

<p align="center">
  <img src="docs/images/pipeline.svg" alt="Pipeline: vertex, triangle and raster stages, each run by every thread and separated by barriers">
</p>


The stage colours match the charts in [Performance](#performance).

The model is loaded once when the program starts. After that, every frame the main thread clears the framebuffer and builds the MVP and normal matrices, then the mesh goes through three stages. Each stage runs on all threads, the main thread included, and a barrier makes sure a stage only starts once every thread has finished the previous one:

- **Vertex stage:** Every thread claims chunks of vertices by incrementing a shared atomic counter, which hands it the start of the next chunk no other thread has taken. Then, each vertex runs through the vertex shader and is projected from clip space to screen space.
- **Triangle stage:** Triangles are also split into chunks that each thread processes. Back faces and degenerate triangles are removed by the sign of their screen space area, and a triangle with all three vertices outside the same frustum plane is culled. Anything crossing a plane is clipped in clip space with the Sutherland–Hodgman algorithm. Near and far use the real planes, while left, right, top and bottom use a guard band 8 times wider than the screen. The raster stage already clamps to the screen, so only geometry far enough off screen to break float precision needs cutting. The new clipped vertices and triangles go to the thread's own clip buffers, so the original mesh itself is never overwritten.
  - **Tile binning:** Each triangle that survives is binned right away by the thread that processed it, as part of this stage. Every thread keeps one bin per 16×16 tile and only appends to its own bins, to avoid using mutexes. Triangles are binned by their screen space bounding box. A bin is a linked list of 64 byte chunks, the size of a cache line, holding 13 triangle IDs each. IDs past the mesh's triangle count index into the clip buffers of the thread that binned them.
- **Raster stage:** Threads claim tiles one at a time through an atomic counter and rasterize every triangle that any thread binned to that tile. With one owner per tile, colour and depth writes to the framebuffer need no synchronization. For each triangle the bounding box is clamped to the tile, and the edge functions are set up once and stepped per pixel. The depth test runs before the fragment shader, so hidden pixels are never shaded, and the varyings of visible ones are interpolated perspective correctly.

Finally, the colour buffer is uploaded to an SDL texture and presented. The render times in [Performance](#performance) include the frmabuffer clear but not this upload.

## Performance

I ran these tests on my Ryzen 7 9800X3D CPU (8 cores, 16 threads) running in WSL2 with a release build at 1280×720. Each number is the median of 200 frames after 20 warm up frames, and excludes the time taken to display it on screen.

### Scaling with threads

<p align="center">
  <img src="docs/images/speedup_16.svg" alt="Speedup from 1 to 16 threads for Sponza and Hairball" width="720">
</p>

Performance scales linearly up to 8 threads (though sponza scales much better than hairball, which is more of a stress test) and after that, scaling slows down significantly (due to SMT, going from 8 to 16 threads makes the frame time only 26% faster on Sponza and 32% faster on the hairball). At 16 threads every logical core is also busy, so other processes running on the machine may affect these results. The hairball scales worse because more of its frame goes to the vertex and triangle stages, which are limited by memory, and to work that runs on one thread (clearing the framebuffer, allocating and freeing buffers): 57% at 16 threads, against 22% on Sponza.

### Scaling per stage

<p align="center">
  <img src="docs/images/stages_hairball_16.svg" alt="Hairball render time per stage from 1 to 16 threads" width="49%">
  <img src="docs/images/stages_sponza_16.svg" alt="Sponza render time per stage from 1 to 16 threads" width="49%">
</p>

Raster scales best, reaching 11.8× on the hairball and 10.5× on Sponza at 16 threads because it's compute heavy and it parallelizes well due to tiles not overlapping and running on separate threads. However, the vertex and triangle stages are more limited by memory, which affects bigger models like hairball the most.

Clearing the framebuffer and allocating and freeing the buffers runs on a single thread and take the same time regardless of the thread count (on 1 thread it takes only 4% of the frame, while at 16 it grows to 31%), which limits the potential speed up we can reach with a larger amount of threads (Amdahl's law). It hurts the hairball the most because the buffers grow with the mesh and it has several times more triangles than Sponza.

<details>
<summary>All results, 1 to 16 threads</summary>

**Hairball** (times in ms)

| Threads | Vertex | Triangle | Raster | Other | Total |
| ------- | ------ | -------- | ------ | ----- | ----- |
| 1 | 29.7 | 33.0 | 179.6 | 9.9 | 252.5 |
| 2 | 15.8 | 19.1 | 92.4 | 10.4 | 137.9 |
| 3 | 11.0 | 13.5 | 63.3 | 10.4 | 98.3 |
| 4 | 8.5 | 10.5 | 47.4 | 10.2 | 76.7 |
| 5 | 7.2 | 8.4 | 38.1 | 10.4 | 64.3 |
| 6 | 6.3 | 7.2 | 31.9 | 10.2 | 55.7 |
| 7 | 5.7 | 6.1 | 27.5 | 10.0 | 49.4 |
| 8 | 5.4 | 5.9 | 24.8 | 10.5 | 46.8 |
| 9 | 5.3 | 6.0 | 24.0 | 11.2 | 46.5 |
| 10 | 5.2 | 5.4 | 21.5 | 11.8 | 43.7 |
| 11 | 5.1 | 5.2 | 19.4 | 11.4 | 41.0 |
| 12 | 5.1 | 5.0 | 18.5 | 11.5 | 40.2 |
| 13 | 5.0 | 4.8 | 17.4 | 11.8 | 39.1 |
| 14 | 5.1 | 4.7 | 16.7 | 11.8 | 38.1 |
| 15 | 5.1 | 4.5 | 15.9 | 11.7 | 37.2 |
| 16 | 4.9 | 4.3 | 15.2 | 11.0 | 35.5 |

**Sponza** (times in ms)

| Threads | Vertex | Triangle | Raster | Other | Total |
| ------- | ------ | -------- | ------ | ----- | ----- |
| 1 | 1.80 | 2.33 | 55.0 | 0.29 | 59.5 |
| 2 | 0.96 | 1.30 | 27.4 | 0.29 | 30.0 |
| 3 | 0.68 | 0.94 | 18.0 | 0.31 | 20.0 |
| 4 | 0.56 | 0.79 | 14.0 | 0.33 | 15.7 |
| 5 | 0.48 | 0.67 | 10.8 | 0.33 | 12.3 |
| 6 | 0.43 | 0.61 | 9.0 | 0.35 | 10.5 |
| 7 | 0.41 | 0.58 | 7.8 | 0.35 | 9.2 |
| 8 | 0.38 | 0.58 | 7.1 | 0.38 | 8.5 |
| 9 | 0.40 | 0.58 | 7.2 | 0.44 | 8.6 |
| 10 | 0.41 | 0.57 | 6.3 | 0.39 | 7.6 |
| 11 | 0.40 | 0.58 | 6.1 | 0.39 | 7.4 |
| 12 | 0.40 | 0.59 | 6.0 | 0.41 | 7.4 |
| 13 | 0.38 | 0.63 | 5.7 | 0.41 | 7.1 |
| 14 | 0.44 | 0.62 | 5.6 | 0.41 | 7.0 |
| 15 | 0.35 | 0.69 | 5.4 | 0.43 | 6.9 |
| 16 | 0.39 | 0.70 | 5.2 | 0.44 | 6.7 |

</details>

## Controls

| Action          | Input                    |
| --------------- | ------------------------ |
| Move            | `W` `A` `S` `D`          |
| Move up / down  | `Space` / `Ctrl`         |
| Look around     | Hold left mouse button and drag |
| Quit            | `Esc`                    |

## Building and running

The project runs on Linux and needs CMake 3.16 or newer, a C11 compiler and SDL2. After cloning, run `git submodule update --init` to also downloads the third party libraries in `vendor/`.

For the best performance, use the Release build, which compiles with `-O3` and LTO. Without a build type, CMake compiles a Debug build instead with `-O0`, `-g`, ASan and UBSan

```sh
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
./build-release/rasterizer path/to/model.obj
```

The models are not in the repository. Sponza and the hairball are in [Morgan McGuire's Computer Graphics Archive](https://casual-effects.com/data/).

## Project structure

```
include/              headers
src/
  main.c                SDL window, main loop, frame timing
  renderer.c            draw_model / draw_mesh, runs the three stages
  vertex_stage.c        vertex stage
  triangle_stage.c      triangle stage: culling, clipping, binning
  raster_stage.c        raster stage: edge functions, depth test, interpolation
  pipeline.c            helpers shared by the stages
  clip.c                frustum clipping and the guard band
  tile.c                tile bins
  shader.c              vertex and fragment shaders
  thread_pool.c         thread pool
  mesh.c                OBJ and MTL loading, mesh normalization
  texture.c             texture loading and sampling
  model.c               model transform
  camera.c              camera and projection
  camera_controller.c   keyboard and mouse camera control
  framebuffer.c         colour and depth buffers
  util.c                small helpers
```

## Resources and credits

Big thanks to [AsperTheDog](https://github.com/AsperTheDog) for all his explanations while I was working on this project and for his [software rasterizer](https://github.com/AsperTheDog/Software-Rasterizer), which he used to walk me through a lot of the concepts.

Other resources:

- [cglm](https://github.com/recp/cglm): vector and matrix maths
- [tinyobjloader-c](https://github.com/syoyo/tinyobjloader-c): OBJ and MTL loading
- [stb](https://github.com/nothings/stb): image loading
- [SDL2](https://www.libsdl.org/): window and frame display
- Sponza by Frank Meinl (Crytek), and the hairball, from [Morgan McGuire's Computer Graphics Archive](https://casual-effects.com/data/)

## Future work

- **Missing features:** Add the top-left fill rule and bilinear filtering or mipmaps for textures.
- **Keep buffers between frames:** Keep the vertex buffer, clip buffers and tile lists alive between frames, and take tile list memory from large blocks that are reused.
- **Thread pool wake up:** Let the workers spin for a short time before sleeping on the barrier, so back to back stages don't each pay to wake them.
- **SIMD with a cache friendly AoSoA layout:** Reorganize the data so AVX2 can process several vertices, triangles or pixels at once, starting with the raster stage, which takes the most time.

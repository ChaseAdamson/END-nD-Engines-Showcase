# END: n-Dimensional Rendering and Physics Engines (project showcase)

**Chase Adamson** · C++17 / OpenGL 4.3 compute · ~36,000 lines (excluding third-party) · developed with Claude Code under my direction

Two custom engines that work in any number of spatial dimensions, plus the showcases and games built on top of them:

- **ReND** (rendering, n-D): generalized from **Franklin**, a real-time renderer that shows what a 4D creature's 3D retina would see, a volume viewed as fog from inside, instead of the usual wireframe projections. The original 4D renderer is open source as [Franklin](https://github.com/ChaseAdamson/Franklin) (an earlier version).
- **PheND** (physics, n-D): rigid bodies, finite-element fracture, fluids, general relativity and quantum mechanics, written once for any dimension N and tested in 2D, 3D, 4D and 5D.

![Franklin](media/franklin.jpg)

> This repository is a showcase: screenshots, descriptions and measured results. The source code is private for now and available on request.

## Showcases

| | |
|---|---|
| ![Black hole](media/shipview.jpg) **ShipView (GR):** first-person flight near a Schwarzschild black hole, ray-traced on the GPU along exact geodesics, with an accretion disk and buoys | ![Spacetime slab](media/spacetime.jpg) **SpacetimeSlab:** a 2+1D slice of black-hole spacetime with time going up; drag an observer and watch worldlines and light cones bend |
| ![Electron](media/electronbox.jpg) **ElectronBox:** one electron in a 1 nm box, the Schrödinger equation solved live on the GPU, with interactive potentials | ![Tornado](media/tornado.jpg) **Tornado:** a tornado chamber where the spin comes only from angular momentum conservation as air flows inward (GPU fluid solver) |
| ![Field](media/field.jpg) **The Field (real-time destruction):** first person on foot or in a truck with a crossbow and cannon; buildings break by finite-element fracture, and every sound is synthesized from the physics | ![Storm](media/storm.jpg) **Storm:** a supercell thunderstorm on nested grids, clouds rendered by marching light through cloud and rain water |
| ![Workshop](media/workshop.jpg) **Workshop:** build mechanical devices, predict them with an inventor's math, then test them in a detailed simulation at two resolutions | ![Castle](media/castle.jpg) **CastleND:** the same castle generated in 2 to 6 dimensions; 4D+ shown as 3D slices, or walked through with Franklin's 4D eye |

![Space combat](media/spacegame.jpg)

**Orbital space combat:** command a mothership and three drones in low Earth orbit against a hidden fleet. Real orbital mechanics, missiles and 20 mm anti-missile turrets (50 rounds/s), fragment cascades through multi-shell hulls, and room-by-room air pressure. A 30-minute battle runs headless for testing.

## Performance: measured optimizations

Recorded during development on a laptop GPU (Intel Iris Xe); "same output" means the image or result was checked to match.

| Optimization | Before → after |
|---|---|
| Hidden-edge test: exact per-edge intervals instead of a 4D ray per pixel | **120 → 23 ms** for edges (frame 150 → 50 ms); 0.015% of pixels differ |
| Outline found from the simplex tree | **39 → 5 ms** |
| Retina binning moved to the GPU | **21.5 → 3.4 ms**, identical image |
| Binning + retina, timed alternately (day / night / road) | **29 → 10, 32 → 12, 23 → 11 ms** |
| Retina-grid binning on big meshes | **~17× faster**, exact |
| Outline edges on all CPU cores (100k tetrahedra) | **31 → 10 ms**, same output |
| Exact tetrahedron fill instead of bounding boxes | **6.7× fewer voxels** (0.49 M vs 3.3 M) |
| Castle level, worst views (tower floor / road) | **90 → 27 ms, 57.6 → 27.9 ms** |
| Fracture stress solve moved to the GPU (2,165 elements) | **66 → 9 ms**; hit frame 128 → 32 ms |
| Destruction: frame after a cannon hit (Field, ~700 pieces) | **~340 → ~145 ms** |
| Destruction: test-wall hit frame | **1.2 s → ~0.2 s**, rubble asleep by ~3.5 s |
| SpacetimeSlab mapping (direct metric formulas, 8 threads) | **7× faster** |
| Rotation matrices built from two columns | **30% faster** |
| Contact solver | **10 passes** hold a stack as well as **24** Jacobi passes |
| Default tesseract | **330 fps**; ~30 ms/frame with ~25,000 tetrahedra |

## Tests

Seven physics test suites, about 185 checks, all passing:

| Suite | Checks (examples) |
|---|---|
| `phend_test` | conservation laws and the inverse-square law generalized: radiation falls as 2^(N−1) per doubling of distance in N dimensions (N = 5: 16.21 vs 16) |
| `quantum_test` | particle in a box in 1–4D, hydrogen ground state, free wave packets |
| `gr_test` | geodesics, orbits and light bending in Schwarzschild spacetime; frames stay orthonormal to 10⁻¹⁶ |
| `mech_test` | stacks, joints and welds in 2D–4D; a 4D stone column stands 1 s with no broken welds (top moves 6 μm); energy never rises |
| `fem_test` | finite-element bars and walls break at the right loads in 2D, 3D and 4D (a bar holds at 0.7× its strength and breaks at 1.3×) |
| `hull_test` | fragment cascades through hull walls conserve momentum (414 pieces, 5 walls deep) |
| `core_test` | n-D geometry: simplices, convex hulls, prisms |

## Tech

C++17, OpenGL 4.3 (compute shaders, GLSL), GLFW, GLM, Dear ImGui, CMake, Linux. Physics and rendering are written once with the dimension N as a parameter.

---

© 2026 Chase Adamson. All rights reserved. Screenshots are from the engines running on a laptop GPU.

<p align="center">
  <img src="https://img.shields.io/badge/AI_RESEARCH-1E3A5F?style=flat-square" alt="AI research" />
  <img src="https://img.shields.io/badge/SYSTEMS_ENGINEERING-0F766E?style=flat-square" alt="Systems engineering" />
  <img src="https://img.shields.io/badge/COMPUTATIONAL_SCIENCE-3F3F46?style=flat-square" alt="Computational science" />
</p>

<h1 align="center">ARIHANT BHARANIDHARAN</h1>

<p align="center"><samp>AI RESEARCH | SYSTEMS ENGINEERING | COMPUTATIONAL SCIENCE</samp></p>

<p align="center">
  Student researcher working on alternative neural architectures, neuro-symbolic reasoning,
  GPU computing, and scientific simulation.
</p>

---

## `01` // Research & Engineering

- **Neural architectures:** alternative sequence models, state-space models, hybrid recurrent systems, and compact language models.
- **Reasoning:** neuro-symbolic methods, symbolic integration, chain-of-reasoning representations, and formal logic.
- **High-performance computing:** GPU computation, performance-oriented kernels, and browser-native parallel runtimes.
- **Computational science:** physics simulation, chemistry-informed modeling, and numerical analysis of dynamical systems.
- **Applied directions:** AI for biotechnology and portable simulation infrastructure for the browser.

## `02` // Independent AI Research

### Minsky Nuclear

An experimental program investigating alternatives to conventional transformer-centric language modeling.

- **Research objectives:** ArcticSSM; hybrid state-space and recurrent architectures; Gated DeltaNet; Chain of Reasoning; Prolog+++ integration; symbolic reasoning; and compact language models.
- **Demonstrated results:** no published evaluation, benchmark result, or completed-model claim is made here. The program remains exploratory, and implementation details are private.

### XStomata

A research line in persistent neural computing substrate.for reasoning systems. Its focus is transactional state management, reconstruction of recurrent state, and interfaces through which memory can be consumed by reasoning pipelines. This describes the research direction rather than a reported performance result.

### XARC

An experimental reasoning-architecture project. Only high-level, non-confidential information is presented here; private implementation details are withheld.

## `03` // Flagship Engineering Projects

### [PhysX-Web](https://github.com/Arihant-Bharanidharan/PhysX-Web_port)

**Browser-native multiphysics, graphics and scientific computing SDK.**

Originally conceived as a web-oriented port of NVIDIA PhysX, the project has evolved into a unified simulation and rendering infrastructure spanning native C++, CUDA, WebAssembly, WebGPU and TypeScript.

| Feature area | What it does | How to think about it |
|---|---|---|
| Runtime and backends | The SDK discovers available WebGPU, WebAssembly, and native CPU/CUDA routes, then creates a session through one TypeScript facade. | Availability is reported per route and platform; an export alone does not mean that a backend supports it. |
| Rigid-body physics | Creates and steps bodies using primitive, mesh, and compound shapes; exposes collision filters, materials, ray/sweep/overlap queries, and fixed/revolute joints. | `PhysX.simple` covers common tasks; `PhysX.physics` and subsystem namespaces expose more controls. |
| Multiphysics | Provides specialized routes for fluids, deformables/FEM, particles, destruction, vehicles, and character systems. | The M30 fluid route uses a Navier–Stokes-based FLIP/APIC solver; other routes have their own backend and qualification status. |
| Thermochemistry | Connects chemistry contexts and surface-kinetics paths with Cantera oracle and native TChem integrations. | Native TChem CPU/CUDA qualification is limited to the documented Debian WSL2/MX450 setup; applications supply mechanism data. |
| WebGPU rendering | Provides a Three.js WebGPU renderer path, shared-device resolution, and simulation/render interop helpers. | Physics and rendering have separate resource lifetimes; device sharing follows explicit ownership rules. |
| Materials and visual effects | Groups PBR-oriented materials, lighting, cascaded/contact shadows, atmospheric transport, clouds, path tracing, and reconstruction/denoising routes. | Optional graphics paths depend on browser, adapter, and installed integrations; check the capability inventory. |
| Geometry and navigation | Exposes geometry utilities, visual BVH construction, mesh-processing integrations, and a Recast navigation adapter. | A visual acceleration structure is distinct from a cooked physics collider. |
| Animation | Groups skeletons, clips, animation controllers/state machines, inverse kinematics, and retargeting helpers. | Individual APIs are capability-reported; the SDK does not promise full DCC or game-engine parity. |
| Audio and acoustics | Provides spatial-audio and mixer-bus routes plus acoustic materials and geometric propagation helpers. | Audio integrations are optional and remain subject to browser and device support. |
| Assets and streaming | Handles supported asset import/export and collider preparation, with SHA-256-verified lossless region delivery, persistent caching, prefetch, and interrupted-transfer recovery. | Delivery preserves canonical bytes. HYPERSTREAM frame-pacing is still unqualified, so no frame-stall bound is promised. |
| Authoring and history | Offers project storage, editor transactions, entity handles, timeline checkpoints, and supported serialization/replay routes. | Formats and lifetimes are documented per route; use generation-aware handles and dispose owned resources. |
| Compute and diagnostics | Exposes WGSL kernel structure checks, native backend discovery/session routes, and capability/telemetry reports. | Kernel exposure and telemetry do not guarantee device execution; unsupported measurements remain unavailable. |

The Genesis SDK provides unified **SIMPLE, ADVANCED and RAW APIs**, designed for scientific simulations, interactive 3D applications, game engines and browser-native development environments.

### How the unified API is organized

- **SIMPLE** (`PhysX.simple`) is the direct path for creating a world, adding bodies, stepping, querying state, and disposing resources.
- **ADVANCED** (`PhysX.physics` and the subsystem namespaces) exposes backend selection, detailed physics routes, graphics, chemistry, streaming, audio, animation, authoring, and diagnostics.
- **RAW** (`PhysX.raw`) lazily loads upstream modules when an application needs an interface that has no stable typed facade route.

Use `discoverBackends()`, `getCapabilities()`, and the machine-readable API inventory to see what can run on the current machine. A route marked verified has evidence for a specific configuration; it does not imply support on every GPU, browser, operating system, or backend.

<details>
<summary>Example: a small WASM simulation</summary>

```ts
import { PhysX } from "physx-web";

const world = await PhysX.simple.createWorld({ backend: "wasm" });
try {
  await PhysX.simple.addGround(world);
  const ball = await PhysX.simple.addSphere(world, {
    position: [0, 3, 0], radius: 0.5, mass: 1,
  });
  for (let frame = 0; frame < 120; frame += 1) {
    await PhysX.simple.step(world, 1 / 60);
  }
  console.log((await PhysX.simple.getBodies(world)).find((body) => body.id === ball.id));
} finally {
  await PhysX.simple.dispose(world);
}
```

</details>

For exact signatures and examples, see the [API reference](https://github.com/Arihant-Bharanidharan/PhysX-Web_port/blob/main/packages/physx-web/docs/api-reference.md), [examples](https://github.com/Arihant-Bharanidharan/PhysX-Web_port/blob/main/packages/physx-web/docs/examples.md), [backend matrix](https://github.com/Arihant-Bharanidharan/PhysX-Web_port/blob/main/packages/physx-web/docs/backend-matrix.md), and [limitations](https://github.com/Arihant-Bharanidharan/PhysX-Web_port/blob/main/packages/physx-web/docs/limitations.md).

**Genesis SDK v0.1.1** is an early public development release.

Install with `npm install physx-web@0.1.1` or `bun add physx-web@0.1.1`.

- [Release notes and downloads](https://github.com/Arihant-Bharanidharan/PhysX-Web_port/releases/tag/v0.1.1)
- [Unified SDK API and usage guide](https://github.com/Arihant-Bharanidharan/PhysX-Web_port/blob/main/packages/physx-web/DOCS.md)
- Project contributor: [Tactmax](https://github.com/Tactmax)

**Current focus:** Close the remaining M32 qualification gaps. M31.B HYPERSTREAM frame-pacing remains incomplete; M33 is deferred to V1.1.

**Status:** V0.1.1 is an early development release, not production-ready. Debian 12 WSL2 and selected Windows Node/WASM paths are verified; WSL2 does not qualify bare-metal Linux.

Built upon NVIDIA PhysX, Blast, Flow, Cantera, TChem, Three.js and other open-source technologies. Unofficial integration; no upstream endorsement is implied.

### [APAX](https://github.com/Arihant-Bharanidharan/Opencode-APAX)

A TypeScript orchestration runtime for OpenCode. The repository documents multi-agent orchestration, mixed serial and swarm execution, task scheduling, dependency management, provider routing, crash recovery, and adaptive execution informed by runtime telemetry.

### [Three-Body Chaos Simulator and Analyzer](https://github.com/Arihant-Bharanidharan/Three-Body-Chaos-Simulator-and-Analyzer)

Numerical software for finite-time stability and chaos diagnostics in heterogeneous Newtonian three-body systems. Its documented stack combines adaptive high-accuracy N-body integration, Lyapunov-spectrum diagnostics, conservation-law and reversibility checks, and claim-gated reporting.

## `04` // Scientific Research

### Abiotic Formation of Aldose Sugars from Alkanes

A theoretical investigation of potential reaction pathways from alkanes to aldose sugars. Candidate pathways are treated as mechanistic hypotheses only: **no experimental laboratory validation has been performed, and no synthesis has been demonstrated.**

## `05` // Languages & Technologies

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA" />
  <img src="https://img.shields.io/badge/WGSL-4B5563?style=flat-square" alt="WGSL" />
  <img src="https://img.shields.io/badge/WebGPU-4B5563?style=flat-square" alt="WebGPU" />
  <img src="https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white" alt="WebAssembly" />
  <img src="https://img.shields.io/badge/Prolog-6B7280?style=flat-square" alt="Prolog" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
</p>

<p align="center"><sub>Technologies used across research and engineering projects; badges do not imply equal proficiency.</sub></p>

## `06` // Current Research Directions

- Efficient neural-symbolic architectures
- Verifiable reasoning
- Scientific computing
- Browser-native simulation infrastructure
- AI-assisted biotechnology
- Open-source engineering

---

<p align="center"><samp>QUESTION | BUILD | VERIFY | ITERATE</samp></p>

<div align="center">

<img src="docs/images/ester-icon.png" width="76" alt="Ester Studio">

# Ester Studio

**Build, compute, analyze, and plot in one local Windows workbench.**

2D/3D &amp; Crystal Modeling · Live Fingertip Physics · Millisecond ML Potentials · Conformers &amp; PES · `.cub` &amp; Wavefunction Plotting · Built-in AI Assistant, MCP &amp; Skill

<p>
  <a href="https://github.com/Ahey1/Ester-Studio/releases/download/v2.2.4/Ester-Studio-v2.2.4-Setup.exe"><strong>Download Windows Installer (v2.2.4)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Ahey1/Ester-Studio/releases/tag/v2.2.4">Release Notes &amp; SHA-256</a>
  &nbsp;&middot;&nbsp;
  <a href="https://space.bilibili.com/3493133310495553">Video Demos</a>
  &nbsp;&middot;&nbsp;
  <a href="#citation-and-license">Cite (BibTeX)</a>
  &nbsp;&middot;&nbsp;
  <a href="README.md">简体中文</a>
</p>

<p><sub>Source Available · Free for Non-Commercial Use · One-Click Windows x64 Installer (No Admin) · Bundled GFN0/1/2-xTB &amp; GFN-FF · On-Demand 102-Element ML Potentials</sub></p>

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/v221/v221-hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/v221/v221-hero-light.png">
    <img src="docs/images/v221/v221-hero-light.png" width="100%" alt="Ester Studio v2.2.4 adaptive light and dark workbench">
  </picture>
</p>

| Capability | What You Do Inside Ester Studio |
| :--- | :--- |
| **Modeling &amp; Input Prep** | 2D sketch or offline image-to-3D and periodic cell editing; live fiber-optic linked Gaussian and ORCA input generation |
| **Live Fingertip Physics** | Grab atoms or groups for 40 ms live relaxation, or attach pN forces, springs, and soft boundaries for mechanical deformation |
| **Bundled xTB + Local ML Potentials** | Bundled `GFN0/1/2-xTB` &amp; `GFN-FF`; on-demand or local-import `AIMNet2`, `OrbMol-v2`, `PET-MAD`, `ORB-v3`, and `MACE` (102 elements, down to 1.1 ms) plus `AnySolv` solvation |
| **Conformers &amp; PES** | Combined sampling, batch optimization, and clustering (fault-tolerant); internal scans, CI-NEB, FSM, double-ended GSM, TS, and synced IRC playback |
| **Wavefunction, `.cub` &amp; Publication Plots** | 50+ Multiwfn real-space functions, multi-cube math (Δρ), 2D filled contours, 1D profiles, ESP / IRI / Hirshfeld, 3D style presets, spectra insets, and auto citations |
| **Built-in AI Assistant, MCP &amp; Skill** | Drive real modeling, optimization, TS search, and plotting via natural language; includes 120+ native MCP tools and an installable Ester Studio Skill for external agents |
| **Adaptive Instrument UI** | 8 light/dark themes (`Spatial` default + matte Dark Studio) and 7 tunable motion packs, with all project files saved locally in `.es` folders |

---

## 1. Modeling, Live Fingertip Physics &amp; Input Prep

Build molecules and periodic unit cells in 3D, sketch 2D structures or convert structure images offline into 3D guesses, and export Gaussian or ORCA inputs straight from the active geometry without copying coordinates by hand.

When shaping flexible structures or testing mechanical strain, switch to **Fingertip Modeling**. A warm xTB or neural-network potential stays alive behind the viewport: hold `Ctrl + Middle-Click` to drag an atom, group, or internal coordinate (bond, angle, dihedral), and the rest of the molecule relaxes live within a **40 ms interactive budget**, then converges when you release. Drop 3D force arrows (constant pN force or eV/Å² springs) and planar, spherical, or cylindrical soft walls into the scene, snap walls magnetically to target atoms, and run staged optimization or steered MD.

<p align="center">
  <img src="docs/images/v221/v221-fingertip-demo.gif" width="100%" alt="Live 3D force handle dragging and magnetic soft wall snapping">
  <br><sub>Dragging 3D vector handles and snapping a planar soft boundary directly onto target atoms</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/v221/v221-fingertip-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/v221/v221-fingertip-light.png">
    <img src="docs/images/v221/v221-fingertip-light.png" width="100%" alt="Fingertip modeling workbench">
  </picture>
</p>

### Molecular, Biomolecular &amp; Crystal Renders

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/adamantane-cpk.png"><img src="docs/images/showcase/adamantane-cpk.png" width="100%" alt="Adamantane CPK"></a><br>
      <sub>Adamantane · CPK</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/crown-space.png"><img src="docs/images/showcase/crown-space.png" width="100%" alt="18-crown-6 space-filling"></a><br>
      <sub>18-Crown-6 · Space-Filling</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/trp-cage-vmd.png"><img src="docs/images/showcase/trp-cage-vmd.png" width="100%" alt="Trp-cage VMD cyan"></a><br>
      <sub>Trp-cage · VMD Cyan</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/barium-titanate-crystal.png"><img src="docs/images/showcase/barium-titanate-crystal.png" width="100%" alt="Cubic BaTiO3"></a><br>
      <sub>Cubic BaTiO₃ Unit Cell</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/copper-111-crystal.png"><img src="docs/images/showcase/copper-111-crystal.png" width="100%" alt="Cu(111) 4-layer slab"></a><br>
      <sub>Cu(111) 4-Layer Slab</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/water-cage-pastel.png"><img src="docs/images/showcase/water-cage-pastel.png" width="100%" alt="Water cage pastel"></a><br>
      <sub>Water Cage · Pastel</sub>
    </td>
  </tr>
</table>

---

## 2. Bundled xTB, Millisecond ML Potentials &amp; Reaction Paths

Out of the box, bundled `GFN0/1/2-xTB` and `GFN-FF` handle pre-optimization, batch conformer search (failed conformers log and skip without stalling the batch), and PES workflows including internal scans, CI-NEB, FSM, double-ended GSM, TS refinement, and IRC playback.

For DFT-level surrogate accuracy at desktop speed, the installer ships with **zero pre-bundled multi-gigabyte weights**. Download or import only the models you need inside the selector (SHA-256 verified, sharing one local runtime), covering **102 elements (H–No)** plus **`AnySolv`** and **`Δ-ALPB`** implicit solvation.

| Model | Target Chemistry &amp; Reference Level | Elements | Charge / Spin | Warm E/G (RTX 5080, 10→1200 atoms) |
| :--- | :--- | :--- | :---: | ---: |
| **AIMNet2 General / NSE / rxn** | Organics, radicals &amp; CHNO reactions · `(U)ωB97M-D3/def2-TZVPP` | 14 main-group (CHNO for rxn) | `q` / `M` | **1.1 – 6.2 ms** (12-atom analytic Hessian `0.14 s`) |
| **OrbMol-v2** | Ions, non-covalent complexes, polymers, TM/Ln · `ωB97M-V/def2-TZVPD` | 83 elements (H–Bi) | `q` / `M` | **7.0 – 66.4 ms** (native functional match for `AnySolv`) |
| **PET-MAD-1.6 XS** | Fixed periodic cells &amp; isolated structures · all-electron `r²SCAN` (default D3(BJ)) | **102 elements (H–No)** | Fixed | **4.2 – 19.6 ms** (`~60 ms` at 4,096 atoms) |
| **ORB-v3 OMat / MACE-MH-1** | Inorganic bulk, defects, dry MOFs, catalytic slabs · `PBE(+U)` / `RPBE` | 89 elements (H–Bi, Ac–Pu) | Fixed | **5.7 – 196.0 ms** (default matched D3; local import for MACE) |
| **MACE-POLAR-1-M** | Molecular crystals, periodic water, polarized phases · `ωB97M-V` | 83 elements (H–Bi) | **Cell `q` / `M`** | **65.8 – 299.0 ms** (user-imported weights) |

<sub>Measured on Windows 11 + RTX 5080 (warm resident broker median E/G latency). AIMNet2-rxn reaches ~409 ms at 1,200 atoms; MACE-POLAR peaks near 15.5 GiB VRAM at 1,200 atoms.</sub>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/v221/v221-net-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/v221/v221-net-light.png">
    <img src="docs/images/v221/v221-net-light.png" width="100%" alt="Interactive ML-potential selector with periodic table">
  </picture>
  <br><sub>Interactive ML-potential picker with highlighted periodic table, functional &amp; dataset facts, RTX 5080 timings, citations, and GPU status</sub>
</p>

<p align="center">
  <a href="docs/images/showcase/workbench-irc.gif">
    <img src="docs/images/showcase/workbench-irc.gif" width="100%" alt="IRC path scrubbing capture">
  </a><br>
  <sub>Interactive IRC path frame scrubbing synced with per-frame bonding and energy profile</sub>
</p>

---

## 3. Wavefunction, Nine-Card `.cub` Studio &amp; Publication Plots

Keep volumetric post-processing and figure polishing in one place instead of chaining glue scripts across separate viewers:

- **Generation &amp; Math**: Trigger **50+ Multiwfn real-space functions** (ρ, ∇²ρ, ELF, LOL, ESP, ALIE, RDG/NCI, IRI, IGMH, orbital-weighted Fukui, STM, ICSS, ETS-NOCV), run multi-cube arithmetic (Δρ), and align grids with rigid transforms.
- **Slices, Profiles &amp; Integrals**: **2D planar slices** (filled heatmap, editable contours, PNG / vector SVG / CSV / TSV export), **1D line profiles**, **2D thickness projections**, and **cell-averaged charge-displacement integrals**.
- **3D Surfaces &amp; Spectra**: **Single-field isosurfaces**, **dual-field color mapping** (ESP, ALIE, sign(λ₂)ρ), and editable IR, Raman, and UV-Vis spectra with peak insets.

<p align="center">
  <img src="docs/images/v221/v221-cube-slice-demo.gif" width="100%" alt="Coumarin HOMO 2D slice live nodal-plane phase flip">
  <br><sub>Scrubbing the Coumarin HOMO slice across the molecular nodal plane flips positive/negative π lobes live with instant hover readouts</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/v221/v221-cube-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/v221/v221-cube-light.png">
    <img src="docs/images/v221/v221-cube-light.png" width="100%" alt="CUBE 9-card grid studio">
  </picture>
</p>

### Featured Wavefunction, 2D Slice, Interaction &amp; Spectra Figures

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="docs/images/v221/v221-cube-coumarin-homo-2d.png"><img src="docs/images/v221/v221-cube-coumarin-homo-2d.png" width="100%" alt="Coumarin HOMO 2D filled contour slice"></a><br>
      <sub>Coumarin HOMO · 2D Filled Contours</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/v221/v221-cube-uracil-viridis-2d.png"><img src="docs/images/v221/v221-cube-uracil-viridis-2d.png" width="100%" alt="Excited electron density 2D emerald contours"></a><br>
      <sub>Excited Electron Density · 2D Emerald Contours</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/dopamine-esp-arial.png"><img src="docs/images/showcase/dopamine-esp-arial.png" width="100%" alt="ESP surface"></a><br>
      <sub>Dopamine Electrostatic Potential (ESP)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/dopamine-homo.png"><img src="docs/images/showcase/dopamine-homo.png" width="100%" alt="Dopamine HOMO"></a><br>
      <sub>Dopamine HOMO</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/benzene-stack-iri-arial.png"><img src="docs/images/showcase/benzene-stack-iri-arial.png" width="100%" alt="Benzene dimer IRI"></a><br>
      <sub>Benzene Dimer IRI</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/water-cage-hirshfeld-arial.png"><img src="docs/images/showcase/water-cage-hirshfeld-arial.png" width="100%" alt="Water cage Hirshfeld surface"></a><br>
      <sub>Water Cage Hirshfeld Surface (dₙₒᵣₘ)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.3%">
      <a href="docs/images/spectra/s03.png"><img src="docs/images/spectra/s03.png" width="100%" alt="UV-Vis with peak inset"></a><br>
      <sub>UV-Vis with Peak Inset</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/spectra/s10.png"><img src="docs/images/spectra/s10.png" width="100%" alt="IR with fingerprint inset"></a><br>
      <sub>IR with Fingerprint Inset</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="docs/images/showcase/water-cage-fingerprint.png"><img src="docs/images/showcase/water-cage-fingerprint.png" width="100%" alt="Hirshfeld fingerprint"></a><br>
      <sub>Water Cage Hirshfeld Fingerprint</sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>Show additional style presets, crystals, and spectra (24 images)</strong></summary>
<br>

<table>
  <tr>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-es-default.png"><img src="docs/images/showcase/dopamine-es-default.png" width="100%" alt="Dopamine ES default"></a><br><sub>Dopamine · ES Default</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-lumo.png"><img src="docs/images/showcase/dopamine-lumo.png" width="100%" alt="Dopamine LUMO"></a><br><sub>Dopamine LUMO</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-density.png"><img src="docs/images/showcase/dopamine-density.png" width="100%" alt="Dopamine electron density"></a><br><sub>Dopamine Electron Density</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/caffeine-pearl.png"><img src="docs/images/showcase/caffeine-pearl.png" width="100%" alt="Caffeine bronze pearl"></a><br><sub>Caffeine · Bronze Pearl</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/images/showcase/benzene-stack-igmh-arial.png"><img src="docs/images/showcase/benzene-stack-igmh-arial.png" width="100%" alt="Benzene dimer IGMH"></a><br><sub>Benzene Dimer IGMH</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-homo-vesta.png"><img src="docs/images/showcase/dopamine-homo-vesta.png" width="100%" alt="VESTA style HOMO"></a><br><sub>VESTA-Style HOMO</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-lumo-vesta.png"><img src="docs/images/showcase/dopamine-lumo-vesta.png" width="100%" alt="VESTA style LUMO"></a><br><sub>VESTA-Style LUMO</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-density-vesta.png"><img src="docs/images/showcase/dopamine-density-vesta.png" width="100%" alt="VESTA style density"></a><br><sub>VESTA-Style Density</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/images/showcase/diamond-vmd.png"><img src="docs/images/showcase/diamond-vmd.png" width="100%" alt="Diamond VMD"></a><br><sub>Diamond · VMD Cyan</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/nacl-crystal.png"><img src="docs/images/showcase/nacl-crystal.png" width="100%" alt="Rock-salt NaCl"></a><br><sub>Rock-Salt NaCl</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/diamond-crystal.png"><img src="docs/images/showcase/diamond-crystal.png" width="100%" alt="Diamond unit cell"></a><br><sub>Diamond Unit Cell</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/nacl-space.png"><img src="docs/images/showcase/nacl-space.png" width="100%" alt="NaCl space-filling"></a><br><sub>NaCl · Space-Filling</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/images/showcase/barium-titanate-pearl.png"><img src="docs/images/showcase/barium-titanate-pearl.png" width="100%" alt="BaTiO3 pearl"></a><br><sub>BaTiO₃ · Bronze Pearl</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/barium-titanate-space.png"><img src="docs/images/showcase/barium-titanate-space.png" width="100%" alt="BaTiO3 space-filling"></a><br><sub>BaTiO₃ · Space-Filling</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/copper-111-space.png"><img src="docs/images/showcase/copper-111-space.png" width="100%" alt="Cu(111) space-filling"></a><br><sub>Cu(111) · Space-Filling</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/workbench-periodic.png"><img src="docs/images/showcase/workbench-periodic.png" width="100%" alt="Periodic crystal view"></a><br><sub>Periodic Crystal View</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/images/spectra/s16.png"><img src="docs/images/spectra/s16.png" width="100%" alt="Raman Stokes with inset"></a><br><sub>Raman Stokes with Inset</sub></td>
    <td align="center" width="25%"><a href="docs/images/spectra/s20.png"><img src="docs/images/spectra/s20.png" width="100%" alt="Water O-H stretch"></a><br><sub>Water O–H Stretch Region</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-orbital-levels.png"><img src="docs/images/showcase/dopamine-orbital-levels.png" width="100%" alt="Dopamine orbital levels"></a><br><sub>Dopamine Orbital Levels</sub></td>
    <td align="center" width="25%"><a href="docs/images/spectra/s06.png"><img src="docs/images/spectra/s06.png" width="100%" alt="ORCA oscillator strength"></a><br><sub>ORCA Oscillator Strength</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/images/spectra/s13.png"><img src="docs/images/spectra/s13.png" width="100%" alt="IR integrated intensity"></a><br><sub>IR Integrated Intensity</sub></td>
    <td align="center" width="25%"><a href="docs/images/spectra/s17.png"><img src="docs/images/spectra/s17.png" width="100%" alt="Raman activity"></a><br><sub>Raman Activity</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/benzene-stack-iri-scatter.png"><img src="docs/images/showcase/benzene-stack-iri-scatter.png" width="100%" alt="IRI scatter"></a><br><sub>IRI Scatter</sub></td>
    <td align="center" width="25%"><a href="docs/images/showcase/dopamine-optimization-hollow.png"><img src="docs/images/showcase/dopamine-optimization-hollow.png" width="100%" alt="Optimization convergence"></a><br><sub>Dopamine Opt Convergence</sub></td>
  </tr>
</table>

</details>

---

## 4. Built-in AI Assistant, MCP / Skill &amp; Adaptive UI

- **Built-in AI Assistant**: Connect major LLM providers inside the app and share the exact same model store, settings, and undo history as manual clicks. Ask in plain language to build structures, optimize, screen conformers, locate TS/IRC endpoints, compute wavefunctions, and render ESP surfaces.
- **Native MCP (120+ Tools) &amp; Standalone Skill**: Exposes 120+ native MCP tools and ships with an installable **Ester Studio Skill** archive (showing the bundled Skill version with one-click sync prompt copy) so external agents such as Claude Code, Codex, or Antigravity can drive full scientific workflows directly.
- **8 Light &amp; Dark Themes + 7 Tunable Motion Packs + Fiber Beam**: Ships in `Spatial` light mode alongside `Celadon`, `Mint`, `Fog`, `Glacier`, `Bento`, `Aurora`, `Precision`, and matte three-tier **Dark Studio**. Motion defaults to `Calm` for long sessions, while hovering Gaussian/ORCA input cards casts a live cross-seam fiber beam straight to the matching keyword line.

<p align="center">
  <img src="docs/images/v221/v221-motion-fiber-demo.gif" width="100%" alt="Theme switching, liquid pill glide, and fiber-optic input linkage">
  <br><sub>Light/Dark skin switch · elastic Liquid rail glide · live cross-seam fiber beam linking parameter cards to input keywords</sub>
</p>

---

## Download &amp; Setup

Run the [Windows x64 installer (v2.2.4)](https://github.com/Ahey1/Ester-Studio/releases/download/v2.2.4/Ester-Studio-v2.2.4-Setup.exe) for a one-click setup with **no admin rights**, Python setup, or WSL required.

> **Upgrading from v2.2.1 or earlier**: Download and run **`Ester-Studio-v2.2.4-Setup.exe`** above (**do not download `update.zip`**, which only applies once you are on the `2.2.4+` installer layout). Pick a **fresh folder** (do not overwrite your `2.2.1` folder), then check **"Import data and environments from an existing Ester Studio directory"** on Step 2 and point to your `2.2.1` directory. Installed ML runtimes, weights, settings, and MCP credentials migrate via same-drive hard links with zero extra disk usage while keeping `2.2.1` intact. Future `2.2.5+` releases will then update in-app automatically.

| Tier | Programs &amp; Models | Notes |
| :--- | :--- | :--- |
| **Bundled** | `GFN0/1/2-xTB`, `GFN-FF` | Ready after install for pre-opt, fingertip mode, conformers, wavefunctions, and PES |
| **On-Demand** | `AIMNet2` / `OrbMol-v2` / `PET-MAD` / `ORB-v3` / `AnySolv` | Download shared runtime &amp; weights from the picker or **Settings → Tools &amp; Files** (SHA-256 verified, domestic mirror racing, ~2.7 GB cache cleanup after activation; `ORB-v3` and `AIMNet2` also support local import) |
| **User-Imported Weights &amp; External Tools** | `MACE-MH-1`, `MACE-POLAR-1-M`, `Multiwfn`, `Gaussian`, `ORCA`, `g-xTB` | `MACE-MH-1` and `MACE-POLAR-1-M` use the academic ASL license and are neither bundled nor hosted; download official weights from the upstream links in the model card (GitHub &amp; `hf-mirror` provided for `MACE-MH-1`) and verify/import locally. Point Settings to local binaries; get `g-xTB` from [official releases](https://github.com/grimme-lab/g-xtb/releases) |

- **Future Lightweight Updates &amp; Compatibility**: Opens existing 2.x `.es` projects. Once installed via `Setup.exe`, future `2.2.5+` upgrades use built-in Ed25519-verified updates that fetch only changed layers by byte range with resume support (~0.3 s switch on restart), or offline via each future release's `update.zip` under **Settings → Auto Update → Local Update Package**.
- **Full Source Code**: Download the complete matching source archive from [`Ester-Studio-v2.2.3-source-code.zip`](https://github.com/Ahey1/Ester-Studio/releases/download/v2.2.3/Ester-Studio-v2.2.3-source-code.zip).

[All Releases](https://github.com/Ahey1/Ester-Studio/releases) · [Video Demos (Bilibili)](https://space.bilibili.com/3493133310495553) · [Issues &amp; Feedback](https://github.com/Ahey1/Ester-Studio/issues)

---

## Citation and License

When publishing work using Ester Studio, state the version and the step performed, and cite the software alongside the underlying methods, ML potentials, external binaries, and structure sources (check entries via **Export Citations** in the top-right corner).

> Zhang, Z. *Ester Studio*, version 2.2.4 [computer software]. GitHub, 2026. https://github.com/Ahey1/Ester-Studio/releases/tag/v2.2.4

```bibtex
@software{zhang2026esterstudio,
  author  = {Zhang, Zixuan},
  title   = {Ester Studio},
  version = {2.2.4},
  year    = {2026},
  url     = {https://github.com/Ahey1/Ester-Studio/releases/tag/v2.2.4}
}
```

Ester Studio 2.2.4 is **source-available and free for non-commercial use**. Commercial use requires prior written permission from the author. See [LICENSE.txt](LICENSE.txt); third-party components and model weights follow their own licenses.

Author: **Zixuan Zhang** · Licensing: `ddwz@sciyue.cn`

<details>
<summary><strong>Show computational details and ML-potential references</strong></summary>
<br>

- **Electronic structure &amp; grids**: Dopamine was optimized at GFN2-xTB with Multiwfn grids (orbitals ±0.030 bohr⁻³ᐟ²; density/ESP at ρ = 0.001 e/bohr³). The 2D CUBE slice figures use real Coumarin HOMO and uracil excited-state electron density grids. [GFN2-xTB](https://doi.org/10.1021/acs.jctc.8b01176) · [Multiwfn](https://doi.org/10.1002/jcc.22885)
- **Neural-network potentials**: AIMNet2 ([Chem. Sci. 2025](https://doi.org/10.1039/D4SC08572H) · [Angew. Chem. 2026](https://doi.org/10.1002/anie.202516763) · [Sci. Adv. 2026](https://doi.org/10.1126/sciadv.aea1557)); OrbMol-v2 / ORB-v3 ([arXiv:2504.06231](https://arxiv.org/abs/2504.06231)); PET-MAD-1.6 ([arXiv:2603.02089](https://arxiv.org/abs/2603.02089)); MACE-MH-1 ([arXiv:2510.25380](https://arxiv.org/abs/2510.25380)); MACE-POLAR-1-M ([arXiv:2602.19411](https://arxiv.org/abs/2602.19411)).
- **Interactions &amp; surfaces**: Parallel-displaced benzene dimer from S66 optimized with GFN2-xTB for IRI/IGMH; water cage Hirshfeld surface at weight 0.5 colored by dₙₒᵣₘ. [S66](https://doi.org/10.1021/ct2002946) · [IRI](https://doi.org/10.1002/cmtd.202100007) · [IGMH](https://doi.org/10.1002/jcc.26812) · [Hirshfeld](https://doi.org/10.1039/B818330A) · [Fingerprint](https://doi.org/10.1039/B203191B)
- **Spectra &amp; sources**: Plotted from Gaussian and ORCA outputs (divinylbenzene via cclib); UV-Vis Gaussian FWHM 0.24 eV, IR/Raman Lorentzian FWHM 20 cm⁻¹, Raman Stokes 532 nm / 298.15 K. Structures from [PubChem](https://pubchem.ncbi.nlm.nih.gov/), [COD](https://www.crystallography.net/cod/), and [PDB 1L2Y](https://www.rcsb.org/structure/1L2Y); visual presets reference [VMD](https://doi.org/10.1016/0263-7855(96)00018-5) and [VESTA 3](https://doi.org/10.1107/S0021889811038970).

</details>

# 1. Truchas Lab Research Showcase

![CFD showcase: Guishan Island landslide tsunami, buoy-wave interaction, and Guandu Bridge local scour](pics/cfd-journey-v2.gif)

Guishan Island landslide tsunami · Buoy-wave interaction · Guandu Bridge local scour (independent numerical simulations).

## Development Journey (2026)

Each solution revealed a new engineering challenge, shaping the next stage of development.

![2026 Development Journey: four Challenge-Action-Result stages](pics/development_journey_2026.png)

*C = Challenge · A = Action · R = Result*

**Why two versions?** Truchas 2.0.0 and 2.5.3 were distinct versions maintained by the laboratory. Version 2.0.0 was my initial target for migrating the legacy computing environment to personal computers. Version 2.5.3 remained the laboratory's primary solver for ongoing research, and researchers needed to modify and recompile its source code. Migrating 2.0.0 therefore solved the portability problem for one version, but a separate migration of 2.5.3 was necessary to support the laboratory's active research.

- **LEGACY SYSTEM MODERNIZATION:** The original Truchas 2.0.0 was confined to aging laboratory machines by its Lahey Fortran toolchain and legacy library and software dependencies. I recreated its build and runtime environment in Windows Subsystem for Linux (WSL) and LXD, resolving version dependencies so the solver could run on modern personal computers.
- **USER ACCESSIBILITY:** The new environment solved portability but introduced a steep installation and operating learning curve. I developed the initial Truchas Slider GUI to simplify environment setup, simulation configuration, execution, and post-processing.
- **SOURCE CODE MODERNIZATION:** The laboratory's main solver, Truchas v2.5.3, still depended on the original 32-bit environment. I independently ported it to 64-bit and verified that the source code could be modified and recompiled. This was the last major solver milestone of my manual development phase.
- **AI-DRIVEN ADAPTATION:** In October 2026, an AI coding agent rapidly surpassed the progress I had made over six months. I adapted my workflow to AI-assisted engineering, retaining responsibility for problem definition, design decisions, and verification. This led to the next-generation [Truchas Slider](https://github.com/slider60213/Truchas-Slider), [Price Slider](https://github.com/slider60213/PriceSlider), [Icon Slider](https://github.com/slider60213/Icon-Slider). I also developed LANL MS3 by integrating the latest LANL Truchas solver with the laboratory's existing rheological and fluid–structure interaction extensions, and established a series of numerical benchmark cases. Validation of the integrated solver remains ongoing.


## 1.1. SLIDER LANL MS3 (Android App for CFD)

*  [👉 Try it]([https://youtu.be/2wgxBXZuq6M](https://github.com/slider60213/Truchas-notes-auto-sync-Public-/releases/tag/Slider_LANL_MS3))  
<div align="center">
  <video src="https://github.com/user-attachments/assets/dbea3a65-cf09-451e-83f4-a927057e5f8f" width="720" controls></video>
  <p><sub>Full-screen Results on Android</sub></p>
</div>

### 1.1.1. Buoy-Wave Interaction
[Method: VFIFE (Vector Form Intrinsic Finite Element) ](Truchas_Lab/II.%20Truchas/A.%20Research%20Results/Buoy-Wave%20Interaction.md)

| ![\|425](pics/Buoy_Global.gif) | ![Buoy\|425](pics/Buoy_Local.gif) |
| ------------------------------ | --------------------------------- |



### 1.1.2. Guishan Island Lanslide
[Method: DBM (Discontinuous Bi-viscous Model) ](Truchas_Lab/II.%20Truchas/A.%20Research%20Results/Guandu_Local_Scour.md)


![](pics/file-20261030055237080.gif)

This page will be available upon publication.

### 1.1.3. Guandu Bridge Local Scour
[Method: DBM (Discontinuous Bi-viscous Model)  ](Truchas_Lab/II.%20Truchas/A.%20Research%20Results/Guishan_Landslide2.md)

![](pics/file-20261030054651462.gif)

This page will be available upon publication.



### 1.1.4. Tuchas Slider (GUI with MeshViewer for Trucahs-WSL)

  ![](pics/file-20261030055927703.gif)
*  Download: [Truchas Slider](https://github.com/slider60213/Truchas-notes-auto-sync-Public-/releases/tag/Trucahs_Slider)
* Tutorial Video: [👉 Youtube](https://youtu.be/2wgxBXZuq6M)  
---

# 2. Release Structure

This repository contains multiple research components and experimental environments. Please refer to the directory below to find and download the corresponding source code, pre-built environments, or data tools.

### 2.1.1. 🐧 WSL & Virtualization Environments
*   **`[WSL-GUI]` Graphical Interface**
    *   *Description:* GUI integration for managed Truchas-WSL workflows.
    *   *Latest Download:* [👉 Release Link](https://github.com/slider60213/Truchas-notes-auto-sync-Public-/releases/tag/Truchas-WSL-GUI)
*   **`[WSL-LXD]` Linux Containers Setup** 
    *   *Description:* Advanced virtualization environment configuration for Truchas.
    *   *Latest Download:* [👉 Release Link](https://github.com/slider60213/Truchas-notes-auto-sync-Public-/releases/tag/Truchas-WSL)
*   **`[WSL-Only]` Core WSL Environment**
    *   *Description:* Basic WSL setup and initialization scripts for research replication.
    *   *Latest Download:* [👉 Release Link](https://github.com/slider60213/Truchas-notes-auto-sync-Public-/releases/tag/Truchas-WSL-only)
*   **`[LXD-Only]` LXD Environment**
    *   *Description:* Standalone LXD container configurations designed to be integrated and combined with the WSL environment.
    *   *Latest Download:* [👉 Release Link](https://github.com/slider60213/Truchas-notes-auto-sync-Public-/releases/tag/Truchas-WSL-LXD)

### 2.1.2. 🤖 Core Agents & Utilities
*   **`[WSL-Agent]` Communication Agent**
    *   *Description:* Background daemon managing host-to-guest communications.
    *   *Latest Download:* [👉 Release Link](https://github.com/slider60213/Truchas-notes-auto-sync-Public-/releases/tag/Truchas-WSL-agent)

### 2.1.3. 📊 Data Processing & Analysis (Matlab)
*   **`[Matlab] GMV Plotter`**
    *   *Description:* Post-processing toolbox utilized for plotting and analyzing GMV simulation data.
    *   *Latest Download:* [👉 Release Link](https://github.com/slider60213/Truchas-notes-auto-sync-Public-/releases/tag/Matlab-GMV_Plotter)

  ![](pics/file-20261007173650505.png)

---

# 3. Timeline of Repo


![](pics/timeline_vertical%208.png)



---

# 4. FYI: 
## 4.1. Rendering & Layout Compatibility
- Due to updates in GitHub's Markdown rendering engine, certain legacy inline styling (such as custom text positioning, colors, and specific image dimensions) may not display correctly directly on Github.  
	  > **Recommended Viewing:** For optimal formatting and full styling support, please clone or download the repository and view the `.md` files using **Obsidian** (Recommended) or **VS Code**.

## 4.2. Anchor Navigation & Deep Linking
- Some internal page jump links (anchors) may not land precisely on the target header due to Markdown rendering differences.
- If the navigation falls short, please check the target section anchor in the URL bar (e.g., `#turn-40`) and locate the corresponding section manually (e.g., search for **Turn 40** in the text).
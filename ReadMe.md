# 1. Truchas Lab Research Showcase

## Development Journey (2026)

Each solution revealed a new engineering challenge, shaping the next stage of development.

```mermaid
flowchart TD
    S1["1. LEGACY MODERNIZATION<br/>C: Aging 32-bit solver<br/>A: Port to WSL + LXD<br/>R: Truchas 2.0.0 (64-bit)"]
    S2["2. USER ACCESSIBILITY<br/>C: Complex setup and operation<br/>A: Build an integrated GUI<br/>R: First Truchas Slider"]
    S3["3. SOURCE CODE MODERNIZATION<br/>C: DBM v2.5.3 still 32-bit<br/>A: Port and recompile DBM<br/>R: Editable 64-bit DBM solver"]
    S4["4. AI-DRIVEN ADAPTATION<br/>C: AI surpassed six months of work<br/>A: Adopt AI-assisted engineering<br/>R: Slider products, MS3 builds and benchmarks"]
    S1 --> S2 --> S3 --> S4
    classDef manual fill:#e7eff8,stroke:#52769d,color:#172b42,stroke-width:1.5px
    classDef ai fill:#fff0d9,stroke:#ba7820,color:#422900,stroke-width:2px
    class S1,S2,S3 manual
    class S4 ai
```

*C = Challenge · A = Action · R = Result*

- **LEGACY SYSTEM MODERNIZATION:** The original CFD solver depended on an aging 32-bit laboratory environment and legacy software libraries. I migrated Truchas 2.0.0 to a 64-bit Windows Subsystem for Linux (WSL) and LXD environment, making it usable on modern personal computers.
- **USER ACCESSIBILITY:** The new environment solved portability but introduced a steep installation and operating learning curve. I developed the initial Truchas Slider GUI to simplify environment setup, simulation configuration, execution, and post-processing.
- **SOURCE CODE MODERNIZATION:** The laboratory's main DBM-enabled solver, v2.5.3, still depended on the original 32-bit environment. I independently ported it to 64-bit and verified that the source code could be modified and recompiled. This was the last major solver milestone of my manual development phase.
- **AI-DRIVEN ADAPTATION:** In October 2026, an AI coding agent rapidly surpassed the progress I had made over six months. I adapted my workflow to AI-assisted engineering, retaining responsibility for problem definition, design decisions, and verification. This led to the next-generation [Truchas Slider](https://github.com/slider60213/Truchas-Slider), [Price Slider](https://github.com/slider60213/PriceSlider), [Icon Slider](https://github.com/slider60213/Icon-Slider), the DBM_MS3 and LANL_MS3 research builds, and a series of numerical benchmark cases. Validation of the newer research builds remains ongoing.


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
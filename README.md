# Cytosplore Simian Viewer

[![Installer: Download](https://img.shields.io/badge/Installer-Download-298646?style=flat-square)](https://viewer.cytosplore.org/#get) [![Tutorial: Simian Viewer](https://img.shields.io/badge/Tutorial-Simian%20Viewer-007ec6?style=flat-square)](https://www.manivault.studio/tutorials/cytosplore-simianviewer) [![Paper: Science 2023](https://img.shields.io/badge/Paper-Science%202023-7052a3?style=flat-square)](https://doi.org/10.1126/science.ade9516) [![Paper: VCBM](https://img.shields.io/badge/Venue-VCBM-35628c?style=flat-square)](https://dx.doi.org/10.2312/vcbm.20231219)

[![Cytosplore: Website](https://img.shields.io/badge/Cytosplore-Website-007ec6?style=flat-square)](https://viewer.cytosplore.org/) [![Powered by: ManiVault Studio](https://img.shields.io/badge/Powered%20by-ManiVault%20Studio-333333?style=flat-square)](https://www.manivault.studio/) [![ManiVault Studio: Source code](https://img.shields.io/badge/ManiVault%20Studio-Source%20code-555555?style=flat-square&logo=github&logoColor=white)](https://github.com/ManiVaultStudio/core)

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#installers">Installers</a> ·
  <a href="#publications">Publications</a> ·
  <a href="#repositories">Repositories</a> ·
  <a href="#development-resources">Development</a> ·
  <a href="#additional-materials">Additional materials</a>
</p>

<img width="1918" height="1121" alt="simianViewerTitle" src="images/simianViewerTitle.png" />

## Overview

Cytosplore Simian Viewer supports comparative exploration of single-cell gene expression across species. Linked views help researchers examine cell populations and compare gene-expression patterns between species.

**Key capabilities:**

- Pairwise and multi-species gene-expression comparison
- Linked embeddings and differential expression
- Cell-type and genomic metadata exploration

### Analysis workflow

<a href="images/simianViewerWorkflow.png"><img width="1405" height="841" alt="Simian Viewer scientific analysis workflow" src="images/simianViewerWorkflow.png" /></a>

[Open full-size workflow figure](images/simianViewerWorkflow.png)

<details open>
<summary><strong>Workflow description</strong></summary>

_Interactive workflow for cross-species transcriptomic analysis in Simian Viewer. The interface enables exploration of cell-by-gene matrices and genomic metadata across primates. It provides an interactive workflow for navigating the data (a). Cell type attributes, including layer distribution and cluster metadata, can be examined (b). Low-dimensional embeddings visualize cellular relationships (c). Differential expression can be computed across species and cell types (d). Selecting HPSE2 shows its expression in astrocytes across human, chimpanzee, gorilla, macaque, and marmoset (e,f). Multi-gene queries are supported, illustrated with B3GALT1 (g). Rapid switching between species facilitates comparative analysis (h). Cell type comparisons, such as SST neurons, are also supported (i). Annotations reveal human-accelerated regions for HPSE2 (j) and their absence for B3GALT1 (k). The unified interface allows verification of queries and comparison of expression patterns across the dataset (l)._

</details>

## Installers

> [!NOTE]
> Prebuilt installers are available from the [Cytosplore Viewer website](https://viewer.cytosplore.org/#get).

**[Download the installer](https://viewer.cytosplore.org/#get)** · **[Follow the Simian Viewer tutorial](https://www.manivault.studio/tutorials/cytosplore-simianviewer)**

For a development setup, see the [component repositories](#repositories) and [development resources](#development-resources).

## Publications

**October 2023 · Science · Research Article**

### [Comparative Transcriptomics Reveals Human-Specific Cortical Features](https://doi.org/10.1126/science.ade9516)

[![DOI: 10.1126/science.ade9516](https://img.shields.io/badge/DOI-10.1126%2Fscience.ade9516-007ec6?style=flat-square)](https://doi.org/10.1126/science.ade9516)

---

**September 2023 · VCBM · Full Paper**

### [Cytosplore Simian Viewer: Visual Exploration for Multi-Species Single-Cell RNA Sequencing Data](https://dx.doi.org/10.2312/vcbm.20231219)

[![DOI: 10.2312/vcbm.20231219](https://img.shields.io/badge/DOI-10.2312%2Fvcbm.20231219-007ec6?style=flat-square)](https://doi.org/10.2312/vcbm.20231219)

## Repositories

Simian Viewer combines project-specific components with shared ManiVault components.

### Components developed for Cytosplore Simian Viewer

| Repository | Role | Code Contributors |
| --- | --- | :---: |
| [SimianViewerPlugin](https://github.com/ManiVaultStudio/SimianViewerPlugin.git) | Coordinates the viewer workflow and provides the distance map view. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/SimianViewerPlugin&columns=6)](https://github.com/ManiVaultStudio/SimianViewerPlugin/graphs/contributors) |
| [SimianViewerPairExpCompPlugin](https://github.com/ManiVaultStudio/SimianViewerPairExpCompPlugin.git) | Provides the pairwise expression comparison view. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/SimianViewerPairExpCompPlugin&columns=6)](https://github.com/ManiVaultStudio/SimianViewerPairExpCompPlugin/graphs/contributors) |
| [SimianViewerMultExpCompPlugin](https://github.com/ManiVaultStudio/SimianViewerMultExpCompPlugin.git) | Provides the multi-species expression comparison view. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/SimianViewerMultExpCompPlugin&columns=6)](https://github.com/ManiVaultStudio/SimianViewerMultExpCompPlugin/graphs/contributors) |
| [ChartLegendViewPlugin](https://github.com/ManiVaultStudio/ChartLegendViewPlugin.git) | Adds the chart legend view used alongside Simian's linked plots. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/ChartLegendViewPlugin&columns=6)](https://github.com/ManiVaultStudio/ChartLegendViewPlugin/graphs/contributors) |

### Reused ManiVault components

| Repository | Role | Code Contributors |
| --- | --- | :---: |
| [ManiVault Studio source code](https://github.com/ManiVaultStudio/core) | Hosts plugins and provides dataset, view, and action APIs. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/core&columns=6)](https://github.com/ManiVaultStudio/core/graphs/contributors) |
| [Scatterplot Plugin](https://github.com/ManiVaultStudio/Scatterplot) | Provides scatterplot visualization for point datasets. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/Scatterplot&columns=6)](https://github.com/ManiVaultStudio/Scatterplot/graphs/contributors) |
| [ClusterDifferentialExpressionPlugin](https://github.com/ManiVaultStudio/ClusterDifferentialExpressionPlugin.git) | Supplies differential-expression analysis used by the comparison views. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/ClusterDifferentialExpressionPlugin&columns=6)](https://github.com/ManiVaultStudio/ClusterDifferentialExpressionPlugin/graphs/contributors) |

*Select a contributor image to open the corresponding repository’s contributor history.*

## Development resources

Simian combines a coordinating view with separate differential-expression, pairwise-comparison, multi-species-comparison, and chart-legend plugins. The tutorial introduces the analysis workflow, while the component guides explain each plugin's build requirements and how it exchanges data and selections with the others. Use these resources to assemble a compatible ManiVault workspace or to modify a view without breaking its connections.

- [Simian Viewer tutorial](https://www.manivault.studio/tutorials/cytosplore-simianviewer): guided analysis workflow.
- [ManiVault Studio website](https://www.manivault.studio/): framework overview, tutorials, and development resources.
- [ManiVault Studio source code](https://github.com/ManiVaultStudio/core#readme): application framework and development setup.
- [SimianViewerPlugin](https://github.com/ManiVaultStudio/SimianViewerPlugin#readme): central view, action coordination, and integration requirements.
- [SimianViewerPairExpCompPlugin](https://github.com/ManiVaultStudio/SimianViewerPairExpCompPlugin#readme): pairwise expression comparison panel.
- [SimianViewerMultExpCompPlugin](https://github.com/ManiVaultStudio/SimianViewerMultExpCompPlugin#readme): multi-species expression comparison panel.
- [ChartLegendViewPlugin](https://github.com/ManiVaultStudio/ChartLegendViewPlugin#readme): linked chart legend view.
- [ClusterDifferentialExpressionPlugin](https://github.com/ManiVaultStudio/ClusterDifferentialExpressionPlugin#readme): differential-expression analysis component.
- [Simian Viewer blog post](https://sbvis.github.io/project_blogs/?post=simianviewer): system design process description.

## Additional materials

The detailed ManiVault action connections between views and plugins are documented in [PLUGIN_CONNECTIONS.md](PLUGIN_CONNECTIONS.md).

## Cytosplore Viewer ecosystem

**Related viewers:** [EvoViewer](https://www.manivault.studio/tutorials/cytosplore-evoviewer) · [GradientSurfer](https://www.manivault.studio/tutorials/cytosplore-gradient-surfer/) · [ATAC Viewer](https://www.manivault.studio/tutorials/cytosplore-atacviewer/)

[All Cytosplore Viewer projects](https://viewer.cytosplore.org/projects/)

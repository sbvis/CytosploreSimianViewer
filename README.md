# Cytosplore Simian Viewer

<img width="1918" height="1121" alt="simianViewerTitle" src="images/simianViewerTitle.png" />

## Overview

Cytosplore Simian Viewer supports comparative exploration of single-cell gene expression across species. Linked views help researchers examine cell populations and compare gene-expression patterns between species.

<img width="1405" height="841" alt="simianViewerWorkflow" src="images/simianViewerWorkflow.png" />

_Interactive workflow for cross-species transcriptomic analysis in Simian Viewer. The interface enables exploration of cell-by-gene matrices and genomic metadata across primates. It provides an interactive workflow for navigating the data (a). Cell type attributes, including layer distribution and cluster metadata, can be examined (b). Low-dimensional embeddings visualize cellular relationships (c). Differential expression can be computed across species and cell types (d). Selecting HPSE2 shows its expression in astrocytes across human, chimpanzee, gorilla, macaque, and marmoset (e,f). Multi-gene queries are supported, illustrated with B3GALT1 (g). Rapid switching between species facilitates comparative analysis (h). Cell type comparisons, such as SST neurons, are also supported (i). Annotations reveal human-accelerated regions for HPSE2 (j) and their absence forB3GALT1 (k). The unified interface allows verification of queries and comparison of expression patterns across the dataset (l)._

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
| [ManiVault Core](https://github.com/ManiVaultStudio/core.git) | Hosts plugins and provides dataset, view, and action APIs. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/core&columns=6)](https://github.com/ManiVaultStudio/core/graphs/contributors) |
| [Scatterplot Plugin](https://github.com/ManiVaultStudio/Scatterplot) | Provides scatterplot visualization for point datasets. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/Scatterplot&columns=6)](https://github.com/ManiVaultStudio/Scatterplot/graphs/contributors) |
| [ClusterDifferentialExpressionPlugin](https://github.com/ManiVaultStudio/ClusterDifferentialExpressionPlugin.git) | Supplies differential-expression analysis used by the comparison views. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/ClusterDifferentialExpressionPlugin&columns=6)](https://github.com/ManiVaultStudio/ClusterDifferentialExpressionPlugin/graphs/contributors) |

## Installers

Installer executable is available from the [Cytosplore Viewer website](https://viewer.cytosplore.org/#get).

## Publications

**October 2023 · Science · Research Article**

### [Comparative Transcriptomics Reveals Human-Specific Cortical Features](https://doi.org/10.1126/science.ade9516)

---

**September 2023 · VCBM · Full Paper**

### [Cytosplore Simian Viewer: Visual Exploration for Multi-Species Single-Cell RNA Sequencing Data](https://dx.doi.org/10.2312/vcbm.20231219)

## Development resources

Simian combines a coordinating view with separate differential-expression, pairwise-comparison, multi-species-comparison, and chart-legend plugins. The tutorial introduces the analysis workflow, while the component guides explain each plugin's build requirements and how it exchanges data and selections with the others. Use these resources to assemble a compatible ManiVault workspace or to modify a view without breaking its connections.

- [Simian Viewer tutorial](https://www.manivault.studio/tutorials/cytosplore-simianviewer): guided analysis workflow.
- [ManiVault Core](https://github.com/ManiVaultStudio/core#readme): application framework and development setup.
- [SimianViewerPlugin](https://github.com/ManiVaultStudio/SimianViewerPlugin#readme): central view, action coordination, and integration requirements.
- [SimianViewerPairExpCompPlugin](https://github.com/ManiVaultStudio/SimianViewerPairExpCompPlugin#readme): pairwise expression comparison panel.
- [SimianViewerMultExpCompPlugin](https://github.com/ManiVaultStudio/SimianViewerMultExpCompPlugin#readme): multi-species expression comparison panel.
- [ChartLegendViewPlugin](https://github.com/ManiVaultStudio/ChartLegendViewPlugin#readme): linked chart legend view.
- [ClusterDifferentialExpressionPlugin](https://github.com/ManiVaultStudio/ClusterDifferentialExpressionPlugin#readme): differential-expression analysis component.

## Additional materials

The detailed ManiVault action connections between views and plugins are documented in [PLUGIN_CONNECTIONS.md](PLUGIN_CONNECTIONS.md).

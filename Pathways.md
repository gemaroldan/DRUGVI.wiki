# Signaling Pathways

The visualizer allows exploration of cellular signaling pathways using data provided by **KEGG PATHWAY**, a biomedical database that collects structured information on molecular processes in human cells.

### What are signaling pathways?

**Signaling pathways** represent sets of molecular interactions (mainly between genes and proteins) that regulate cellular functions such as proliferation, apoptosis, or immune response. They are essential for understanding physiological processes and diseases.

### Data used

For the representation of these pathways, the **KEGG PATHWAY** database was used, specifically:

- Human pathways (`hsaXXXXX`) relevant to signaling and disease.
- Genes/proteins involved in each pathway.
- Functional relationships between entities (activation, inhibition, etc.).
- Hierarchical and graphical structure.

### How to access the pathways

1. Go to the **“Pathways”** module from the visualizer’s main menu.
2. Select a pathway from the dropdown list or use the search by name or ID (`hsaXXXXX`).
3. The pathway will be loaded as an interactive graph.

![DRUGVI pathways](./images/pathways.png)

### Interacting with the pathway

Once the pathway is loaded, the user can:

- **Explore the graph**.
- **View detailed information** for each node (gene name, function, external links).
- **Highlight selected genes** with known pharmacological interactions.

### Example of use

1. Search for the **"PI3K-Akt signaling pathway"** (`hsa04151`).
2. Visualize the graph and locate genes such as **AKT1**, **PIK3CA**, **MTOR**.
3. Identify genes or metabolites using colors or icons.

## Filters

The visualizer includes several filters to facilitate the analysis of loaded pathways. These filters allow focusing the visualization according to biological or functional criteria:

- **Effector genes**: when a pathway is loaded, a filter is applied by default that shows only the **effector nodes**. These correspond to genes or proteins located at the end of the signaling cascade, responsible for executing the cellular response. This filter highlights the functional output points of the pathway, allowing the user to focus on biologically or clinically relevant effectors.

- **Effector gene starts**: this filter allows visualizing only the nodes that act as entry points toward the effector nodes. They represent key upstream elements whose activation directly leads to a specific cellular response. This filter is loaded only with the entry genes corresponding to the selected effector gene.

## Results

### Example of use
From the signaling pathway, perform the following steps:

4. Selecting the effector node shows all paths from all possible starts to the selected node (final node).

![DRUGVI pathways_effector_gene](./images/pathways_effector_gene.png)

5. Selecting the start of the effector node shows the path from the selected starting node to the selected effector node (final node).

![DRUGVI pathways_ini_effector_gene](./images/pathways_ini_effector_gene.png)

# Additional Notes

- Pathways may take a few seconds to load due to the complexity of the graph.
- Some genes may be involved in multiple pathways; this relationship can be explored from the corresponding node.
- Node details include cross-referenced information with drug databases.
- The metabolites are represented by circles.

---

This module is designed to facilitate functional analysis and hypothesis generation for drug discovery and repurposing.


[< Previous](./Introducction 'Introducction') | [> Next](./Selected-Node 'Selected Node')
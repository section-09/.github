# Section 9
## Python Computational Ecosystem: Design, Architecture and Development Philosophy

**Status:** Architectural proposal  
**Scope:** Core package responsibilities, package boundaries, workflow conventions and prospective ecosystem extensions.

---

## 1. Overview

**Section 9** is the proposed umbrella identity for a collection of interoperable Python packages supporting data handling, scientific analysis, computational modelling, machine intelligence and reproducible analytical workflows.

The ecosystem is inspired by the characters and organisational structure of *Ghost in the Shell: Stand Alone Complex*. The names are not merely thematic: they provide a useful conceptual framework for assigning distinct responsibilities to packages.

The central architectural principle is:

> **Tachikoma handles and presents data; Batou performs analytical computation; Kusanagi provides learning-based intelligence; Aramaki may coordinate workflows across the ecosystem.**

Other prospective packages, including Ishikawa, Togusa, Saito and Paz, may eventually provide specialised capabilities that do not naturally belong in the three core computational packages.

The intention is to build a coherent ecosystem of independently useful packages with consistent interfaces, clear dependency boundaries and a shared approach to reproducible analysis.

### Core packages

| Package | Import alias | Status | Primary responsibility |
|---|---|---|---|
| `tachikoma` | `tkm` | Existing foundation | Data manipulation, preparation and visualisation |
| `batou` | `bto` | Proposed core package | Statistical and analytical computation |
| `kusanagi` | `ksn` | Proposed core package | Machine learning and computational intelligence |

### Prospective ecosystem packages

| Package | Suggested alias | Status | Potential responsibility |
|---|---|---|---|
| `aramaki` | `amk` | Prospective | Workflow orchestration and ecosystem integration |
| `ishikawa` | `ikw` | Undecided | Computational infrastructure and external integrations |
| `togusa` | `tgs` | Undecided | Quality assurance, validation and testing |
| `saito` | `sai` | Undecided | Optimisation, simulation and specialised algorithms |
| `paz` | `paz` | Undecided | Security, access control and data protection |

The additional packages are possibilities, not commitments. Their boundaries should be established only when there is a concrete body of functionality that justifies a separate package.

---

## 2. Architectural philosophy

The packages should be separated primarily by **computational responsibility and level of abstraction**, rather than simply by the data structures they operate on.

A DataFrame, for example, may be used by all three core packages. Its manipulation belongs in Tachikoma, statistical analysis of its contents may belong in Batou, and learning a predictive model from it may belong in Kusanagi.

Likewise, a NetworkX graph is a data structure that can be constructed and manipulated in Tachikoma, analysed using graph-theoretical methods in Batou, or used as input to a graph neural network in Kusanagi.

This leads to three distinct responsibilities:

1. **Data infrastructure — Tachikoma:** prepare, manipulate, transform, store and present data.
2. **Analytical computation — Batou:** apply established statistical, mathematical and analytical methods to derive information from data.
3. **Machine intelligence — Kusanagi:** learn patterns, representations and predictive relationships from data.

These boundaries should be practical rather than artificially rigid. Where a function's responsibility is ambiguous, its purpose and abstraction level should determine its location.

### 2.1 Tachikoma: data infrastructure and presentation

Tachikoma provides the general-purpose foundation used to handle data throughout the ecosystem.

Its responsibility is to provide reusable operations for preparing, manipulating, transforming, converting and presenting data. It should not need to understand the analytical meaning of every object it handles.

Its scope includes:

- DataFrame, Series, array, list and dictionary manipulation.
- Column and multi-column operations.
- Data loading, saving and format conversion.
- Generic preprocessing and scaling.
- Construction and manipulation of data structures, including NetworkX graphs.
- General-purpose figure creation, plotting, styling and export.
- Reusable data-processing workflows.

Tachikoma should remain useful independently of Batou and Kusanagi.

### 2.2 Batou: statistical and analytical computation

Batou provides implementations of established analytical, statistical and mathematical methods.

Its responsibility is to accept prepared data, perform a defined computation and return structured analytical results.

Its scope includes:

- Dimensionality reduction, including PCA, PCoA, UMAP and t-SNE.
- Clustering, including HDBSCAN, K-means and hierarchical clustering.
- Statistical inference and hypothesis testing.
- Regression and conventional statistical modelling.
- Distance, dissimilarity and similarity calculations.
- Graph-theoretical analysis and network metrics.
- Analytical evaluation and diagnostic measures.
- Extraction and organisation of method-specific results, such as coordinates, loadings, rankings, labels and membership assignments.

Batou should not be responsible for general data manipulation or figure rendering. It should return results in formats that can be inspected, transformed and visualised using Tachikoma.

### 2.3 Kusanagi: machine learning and computational intelligence

Kusanagi provides learning-based computational methods.

Its responsibility is to implement systems that learn patterns, representations or predictive relationships from data, rather than simply applying a fixed analytical transformation.

Its scope may include:

- Conventional machine learning, including SVMs, Random Forests and gradient-boosting methods.
- Deep learning and neural networks.
- Graph neural networks and graph representation learning.
- Embedding and representation learning.
- Predictive modelling and forecasting.
- Anomaly detection.
- Reinforcement learning.
- Natural language processing and large language models.
- Generative AI and retrieval-augmented generation.
- Model optimisation, evaluation and explainability.

Kusanagi should use Tachikoma for general data handling and presentation, while exposing model-specific training, inference and evaluation functionality through its own interfaces.

---

## 3. Functional allocation and package boundaries

The following allocation provides an initial guide for deciding where existing and future functions should live.

| Functionality | Package | Rationale |
|---|---|---|
| DataFrame column operations | `tkm` | General data manipulation |
| Multiple-column operations | `tkm` | Repeated applications of data operations |
| List and dictionary operations | `tkm` | General-purpose data handling |
| Array manipulation | `tkm` | General-purpose data handling |
| Loading and saving data | `tkm` | Data I/O |
| Generic data cleaning and transformation | `tkm` | Data preparation |
| Generic scaling and normalisation | `tkm` | Reusable preprocessing |
| Network construction | `tkm` | Creation of data structures |
| Network manipulation and conversion | `tkm` | Structural data operations |
| Network filtering and subsetting | `tkm` | Structural data operations |
| Network metrics and centrality | `bto` | Graph-theoretical analysis |
| Community detection and topology analysis | `bto` | Analytical computation |
| PCA, PCoA, UMAP and t-SNE | `bto` | Dimensionality reduction |
| HDBSCAN and other clustering methods | `bto` | Analytical modelling |
| Statistical tests and inference | `bto` | Statistical analysis |
| Regression and conventional statistical models | `bto` | Statistical modelling |
| Analytical result extraction | `bto` | Method-specific outputs |
| SVM, Random Forest and boosting | `ksn` | Machine learning |
| Neural networks and GNNs | `ksn` | Deep learning |
| Learned embeddings and representations | `ksn` | Representation learning |
| Forecasting and predictive systems | `ksn` | Learning-based prediction |
| LLMs, RAG and generative AI | `ksn` | Generative intelligence |
| General-purpose plotting | `tkm` | Visualisation infrastructure |
| Analytical overlays and annotations | `tkm` | Reusable presentation operations |
| Analytical and model-specific figure rendering | `tkm` | Presentation of results, independent of their origin |

### 3.1 Network functionality: structure versus analysis

Network functionality is a useful example of the distinction between data manipulation and analytical computation.

A NetworkX graph is fundamentally a data structure consisting of nodes, edges and associated attributes. Its construction and structural manipulation therefore belong in Tachikoma.

**Tachikoma network functionality may include:**

- Constructing graphs from edge lists, adjacency matrices or DataFrames.
- Adding and removing nodes and edges.
- Updating node and edge attributes.
- Filtering and subsetting networks.
- Combining or comparing graph structures.
- Extracting node and edge attributes.
- Converting between graph and tabular representations.
- Extracting connected components as graph objects.

**Batou network functionality may include:**

- Degree and centrality measures.
- Betweenness, closeness and eigenvector centrality.
- Community detection.
- Clustering coefficients.
- Shortest-path analysis.
- Graph density and topology.
- Network-level and node-level statistical measures.

**Kusanagi graph functionality may include:**

- Graph neural networks.
- Node and graph embeddings.
- Link prediction.
- Graph classification.
- Graph representation learning.
- Learned node and graph similarity.

The distinction is therefore:

- `tkm.network`: construct and manipulate graph structures.
- `bto.network`: analyse graph properties.
- `ksn.graph`: learn from graph structures.

### 3.2 Preprocessing and scaling

Generic preprocessing should reside in Tachikoma because it is useful across many analytical and machine-learning methods.

Examples include:

- Scaling and standardisation.
- Normalisation.
- Generic transformations.
- Data cleaning and preparation.

Model-specific fitted transformations, where parameters are learned from training data and subsequently applied consistently to new observations, may belong in Batou or Kusanagi depending on the model and intended use.

The distinction is between a general-purpose data transformation and a component that forms part of a model's training and inference pipeline.

---

## 4. Visualisation philosophy

Visualisation is a distinct responsibility from analytical computation and machine learning. However, it does not necessarily need to be a separate package.

The preferred approach is to centralise plotting functionality in Tachikoma.

This is consistent with the principle that Tachikoma handles both the preparation and presentation of data, irrespective of where the data or analytical results originated.

For example, a PCA result generated by Batou, an embedding generated by Kusanagi or a manually constructed DataFrame should all be suitable inputs to Tachikoma's plotting functions.

### 4.1 General-purpose visualisation

Tachikoma's figure functionality may include:

- Scatterplots, line plots and other general-purpose plots.
- Figure and axes configuration.
- Colour palettes and colormap utilities.
- Confidence ellipses.
- Centroids and other analytical overlays.
- Annotations and styling.
- Figure saving and export.
- Reusable plotting configurations.

### 4.2 Analytical visualisation

Method-specific plots should also be implemented through Tachikoma, provided that they operate on supplied results rather than owning the underlying analytical computation.

Examples include:

- PCA biplots and loading plots.
- PCoA plots.
- UMAP and t-SNE projections.
- Cluster visualisations.
- Dendrograms.
- Statistical diagnostic plots.
- Machine-learning performance plots.
- Feature-importance and explainability plots.

The key principle is that **Batou and Kusanagi generate analytical results; Tachikoma renders and presents them.**

This avoids duplicating plotting infrastructure and keeps visualisation independent of the library used to generate the results.

A separate visualisation package could be considered in the future if plotting functionality becomes sufficiently substantial to justify independent installation, dependencies and development. It is not currently necessary.

---

## 5. Workflow architecture

An existing Tachikoma `Workflow` class provides a mechanism for chaining data-processing operations. This is an important part of the current architecture and should remain in Tachikoma.

The class is intended to organise and execute repeatable sequences of data-manipulation functions. It should not be confused with a broader workflow orchestration system.

A useful distinction is:

| Workflow level | Responsibility | Package |
|---|---|---|
| Data workflow | Chain and execute data-processing operations | `tkm` |
| Analytical method | Execute an individual analytical computation | `bto` |
| Learning operation | Train, evaluate or execute a learning-based model | `ksn` |
| End-to-end orchestration | Coordinate operations across packages and analysis stages | Potentially `amk` |

### 5.1 Tachikoma Workflow

The existing `Workflow` class should remain focused on data manipulation.

It provides a reusable way to codify operations that would otherwise be repeated manually in notebooks or scripts.

For example:

```python
import tachikoma as tkm

workflow = tkm.Workflow(...)

processed_data = workflow.run(data)
```

The exact API is determined by the existing implementation. The important architectural point is that the class remains responsible for chaining Tachikoma-compatible data operations.

### 5.2 Future Aramaki orchestration

Aramaki may eventually coordinate complete analytical workflows across multiple packages.

For example, it could manage:

1. Data loading and preparation through Tachikoma.
2. Statistical analysis through Batou.
3. Machine-learning operations through Kusanagi.
4. Result handling and visualisation through Tachikoma.
5. Execution order, configuration, intermediate outputs and reproducibility.

Aramaki should not duplicate the existing Tachikoma `Workflow` class. Instead, it could operate at a higher level, coordinating workflows and computational operations provided by the other packages.

Aramaki is therefore a prospective orchestration layer, not a prerequisite for using the core packages.

---

## 6. Notebook and analysis project convention

A particularly important part of the Section 9 philosophy is the separation of exploratory analysis, reusable implementation and configuration.

The established analysis structure uses three files for each analysis step:

```text
analysis_step/
├── notebook.ipynb
├── workflows.py
└── config.py
```

Each file has a distinct responsibility.

### 6.1 `notebook.ipynb`: execution and interpretation

The notebook is the user-facing analytical document.

It should communicate:

- The purpose of each analysis step.
- The operations being performed.
- Relevant intermediate and final results.
- Figures and tables.
- Interpretation and observations.
- Conclusions and next steps.

The notebook should avoid becoming a repository of lengthy, repeatedly implemented processing logic.

### 6.2 `workflows.py`: reusable operations

This file contains codified data-processing workflows, generally implemented using Tachikoma's `Workflow` class.

It separates repeatable implementation details from the user-facing notebook.

The intention is that a notebook can import and execute a named workflow rather than repeatedly defining the same sequence of data operations.

Analytical or machine-learning pipelines may also be organised here where appropriate, while their underlying computations remain implemented in Batou or Kusanagi.

### 6.3 `config.py`: parameters and configuration

This file contains analysis-specific configuration, including:

- Variables and constants.
- Lists of function arguments.
- Plotting configurations.
- Model parameters.
- Relevant paths and filenames.
- Other step-specific settings.

This keeps implementation logic separate from the parameters used to execute it.

General-purpose function defaults and behaviour should remain in the relevant package; experiment-specific settings should remain in the analysis project.

### 6.4 Intended notebook experience

The objective is a clean, readable notebook in which the sequence of operations is immediately apparent.

A typical data-processing section might look like:

```python
# Imports
import tachikoma as tkm

from workflows import process_data

# Execute workflow
df = process_data(data)

# Preview
df.head()
```

A typical figure-generation section might look like:

```python
# Imports
import tachikoma as tkm

from workflows import process_data
from config import FIGURE_CONFIG

# Prepare data
df = process_data(data)

# Generate figure
fig, ax = tkm.figure.scatter.plot(
    df,
    **FIGURE_CONFIG
)

# Add analytical overlays
tkm.figure.scatter.centroid(df, ax=ax)

# Style and export
tkm.figure.scatter.style(ax=ax, **FIGURE_CONFIG["style"])
tkm.figure.save(fig, "results/scatterplot.png")
```

A typical analytical section might look like:

```python
import tachikoma as tkm
import batou as bto

from workflows import prepare_data
from config import PCA_CONFIG

# Prepare data
df = prepare_data(data)

# Perform analytical computation
results = bto.decomposition.pca(
    df,
    **PCA_CONFIG
)

# Visualise results
fig, ax = tkm.figure.scatter.plot(
    results.coordinates
)

tkm.figure.save(fig, "results/pca.png")
```

These examples are illustrative. The precise APIs and result structures should follow the implementations developed within each package.

### 6.5 Exploratory-to-reproducible development

The intended development process is:

1. **Explore:** initially investigate data and methods in a flexible, iterative manner to obtain results and develop an interpretation.
2. **Consolidate:** identify repeated or sufficiently stable operations.
3. **Codify:** implement reusable data-processing sequences in `workflows.py`, using Tachikoma's `Workflow` class where appropriate.
4. **Configure:** move analysis-specific parameters and function arguments into `config.py`.
5. **Execute:** retain the notebook as a clean, user-facing sequence of imports, workflow calls, computations and previews.
6. **Interpret:** present and discuss the results, including figures and tables.

This approach allows exploratory work to remain flexible while ensuring that finalised analyses are readable, reproducible and maintainable.

---

## 7. Package interaction and dependency principles

The packages should be independently installable and useful, while following consistent interfaces and avoiding unnecessary dependencies.

### 7.1 Dependency direction

The preferred dependency arrangement is:

- Batou may depend on Tachikoma.
- Kusanagi may depend on Tachikoma.
- Aramaki may integrate Tachikoma, Batou and Kusanagi.
- Tachikoma should not depend on Batou or Kusanagi.
- Batou and Kusanagi should not need to depend on one another by default.

Conceptually:

```text
                 ARAMAKI
          (future orchestration)
                    |
          ---------------------
          |         |         |
        BATOU    KUSANAGI   TACHIKOMA
          |         |         |
          ---------+----------
                    |
             DATA FOUNDATION
```

This is a conceptual relationship rather than a requirement for every package to import every package beneath it. In particular, Batou and Kusanagi should remain independently usable.

### 7.2 Consistent input and output conventions

Batou and Kusanagi should return predictable, accessible result objects.

For example, a PCA result might expose:

```python
results.coordinates
results.loadings
results.explained_variance
results.explained_variance_ratio
results.model
```

An HDBSCAN result might expose:

```python
results.labels
results.probabilities
results.cluster_persistence
results.model
```

The exact attributes will depend on the method, but the general principle is that analytical outputs should be structured and easy to inspect.

Where practical, results should be represented using familiar Python objects such as DataFrames, arrays and well-defined result containers.

This makes them straightforward to process and visualise through Tachikoma.

### 7.3 Plotting independence

Plotting functions should generally accept data structures and analytical outputs rather than requiring a particular model object or implementation library.

For example, Tachikoma should be able to plot PCA coordinates regardless of whether they originated from Batou, Scikit-learn or another source.

### 7.4 Optional dependencies

Packages should avoid imposing unnecessary dependencies on users.

For example, someone installing Tachikoma solely for DataFrame manipulation should not necessarily need every plotting or graph-related dependency.

Where appropriate, use optional dependency groups or extras for functionality such as:

- Plotting and visualisation.
- NetworkX integration.
- Statistical and analytical methods.
- Machine-learning frameworks.
- Deep-learning and graph-learning frameworks.

The exact dependency strategy should be determined during package implementation.

### 7.5 Consistency across packages

Where appropriate, the packages should share conventions for:

- Function naming and argument structures.
- Validation and error handling.
- Type hints and documentation.
- Return values and result containers.
- Configuration and parameter handling.
- Logging and reproducibility.
- Testing and code quality.

The aim is for a user familiar with one Section 9 package to find the others predictable.

---

## 8. Prospective ecosystem packages

The following packages are potential extensions. Their roles are deliberately provisional and should not be treated as settled architecture.

### 8.1 Aramaki (`amk`): orchestration and integration

**Status:** Prospective overarching package.

Aramaki is inspired by Daisuke Aramaki's role as the head of Section 9. It is therefore a natural candidate for coordinating operations across the ecosystem.

Potential responsibilities:

- End-to-end workflow orchestration.
- Integration between Section 9 packages.
- Execution order and dependency management.
- Pipeline configuration.
- Intermediate result management.
- Experiment tracking and provenance.
- Reproducibility and workflow execution.
- Project-level analytical organisation.

Aramaki should coordinate existing functionality rather than reimplementing data manipulation, statistical methods or machine-learning algorithms.

Its relationship to Tachikoma's `Workflow` class should be complementary: Tachikoma chains data operations, while Aramaki may coordinate larger workflows across packages and analysis stages.

Suggested import:

```python
import aramaki as amk
```

### 8.2 Ishikawa (`ikw`): infrastructure and integrations

**Status:** Undecided; potential domain identified.

Ishikawa is associated with technical investigation, information systems and hacking. This makes him a possible fit for computational infrastructure and external systems.

Potential responsibilities:

- API clients and external data retrieval.
- Database connectivity.
- Web scraping and data acquisition.
- File-system and environment management.
- Parallel and distributed computation.
- HPC and SLURM integration.
- Logging and monitoring.
- Computational resource management.
- Data provenance and external-system interfaces.

This package could be particularly useful for reusable infrastructure supporting scientific and computational workflows.

Suggested import:

```python
import ishikawa as ikw
```

### 8.3 Togusa (`tgs`): quality assurance and validation

**Status:** Undecided; potential domain identified.

Togusa could provide functionality concerned with ensuring the reliability, validity and quality of computational operations and their outputs.

Potential responsibilities:

- Data validation.
- Schema and type checking.
- Quality-control metrics.
- Input and output validation.
- Testing utilities.
- Reproducibility checks.
- Pipeline validation.
- Statistical and analytical quality checks.
- Monitoring for unexpected outputs or data drift.

This would be distinct from the validation implemented internally by each package. Togusa would provide reusable, cross-package quality-assurance capabilities.

Suggested import:

```python
import togusa as tgs
```

### 8.4 Saito (`sai`): optimisation and specialised algorithms

**Status:** Undecided; potential domain identified.

Saito could provide specialised computational methods that do not naturally fit within the more general responsibilities of Batou or Kusanagi.

Potential responsibilities:

- Numerical and algorithmic optimisation.
- Simulation.
- Stochastic algorithms.
- Search and heuristic methods.
- Parameter optimisation.
- Computational algorithms.
- Specialised mathematical methods.

The precise boundary would need careful consideration because optimisation is relevant to both conventional analytical methods and machine learning. Saito should only be established if there is a sufficiently distinct collection of functionality to justify it.

Suggested import:

```python
import saito as sai
```

### 8.5 Paz (`paz`): security and data protection

**Status:** Undecided; potential domain identified.

Paz could provide reusable security and access-control functionality across the ecosystem.

Potential responsibilities:

- Authentication and authorisation.
- Access control.
- Credential and secret management.
- Secure configuration.
- Data protection utilities.
- Encryption-related integrations.
- Security auditing.
- Safe handling of sensitive data.

This is a prospective domain rather than an immediate requirement. Security functionality should be designed carefully and should rely on established, well-maintained security libraries rather than custom cryptographic implementations.

Suggested import:

```python
import paz
```

---

## 9. Suggested repository and ecosystem organisation

Section 9 should initially function as an ecosystem identity and organisational namespace, rather than necessarily being another Python import.

The packages should be independently installable and maintainable.

An illustrative repository organisation might be:

```text
section9/
│
├── tachikoma/
│   ├── src/
│   │   └── tachikoma/
│   ├── tests/
│   ├── pyproject.toml
│   └── README.md
│
├── batou/
│   ├── src/
│   │   └── batou/
│   ├── tests/
│   ├── pyproject.toml
│   └── README.md
│
├── kusanagi/
│   ├── src/
│   │   └── kusanagi/
│   ├── tests/
│   ├── pyproject.toml
│   └── README.md
│
├── aramaki/
├── ishikawa/
├── togusa/
├── saito/
└── paz/
```

This is a conceptual organisation; each package could alternatively live in its own repository under a shared Section 9 organisation.

The ecosystem could eventually share:

- Documentation conventions and a common documentation site.
- Development and contribution standards.
- Testing conventions.
- Versioning and release policies.
- Dependency and compatibility policies.
- Shared examples and tutorials.
- Common design and API conventions.

The decision between a monorepo and separate repositories can be made independently of the package architecture.

---

## 10. Development priorities

The ecosystem should grow incrementally rather than attempting to implement every proposed package at once.

A sensible development order would be:

### Stage 1: Establish the core boundaries

- Consolidate existing Tachikoma functionality.
- Formalise its data manipulation, preprocessing, network manipulation and visualisation modules.
- Preserve and document the existing `Workflow` class.
- Establish consistent naming, argument and return-value conventions.

### Stage 2: Develop Batou

- Move or implement PCA, PCoA, UMAP and HDBSCAN functionality.
- Standardise analytical result objects.
- Add graph metrics and statistical methods.
- Ensure outputs integrate cleanly with Tachikoma.

### Stage 3: Develop Kusanagi

- Establish machine-learning interfaces.
- Add conventional ML and deep-learning functionality.
- Develop graph-learning and embedding capabilities.
- Establish consistent training, inference and evaluation outputs.

### Stage 4: Consider Aramaki

- Identify workflows that span multiple packages.
- Establish orchestration requirements.
- Integrate existing Tachikoma workflows rather than replacing them.
- Add experiment and execution management where justified.

### Stage 5: Evaluate additional packages

Introduce Ishikawa, Togusa, Saito or Paz only when there is a clear functional requirement and a sufficiently coherent body of functionality to justify a separate package.

---

## 11. Guiding principles

The following principles summarise the intended design philosophy of Section 9.

1. **Separation of responsibility:** each package should have a clearly defined computational purpose.

2. **Data-first infrastructure:** Tachikoma provides common data-handling and presentation capabilities used throughout the ecosystem.

3. **Computation independent of presentation:** Batou and Kusanagi derive analytical information; Tachikoma handles its presentation.

4. **Structure versus analysis:** manipulating a data structure belongs in Tachikoma; deriving analytical information from it belongs in Batou or Kusanagi.

5. **Learning versus established analytical methods:** Batou implements conventional statistical and analytical methods; Kusanagi implements learning-based computational systems.

6. **Reusable workflows:** repeated data-processing operations should be codified rather than duplicated across notebooks.

7. **Configuration separated from implementation:** analysis-specific parameters should be externalised from reusable function logic.

8. **Readable user-facing analysis:** notebooks should communicate the analytical process without being cluttered by implementation details.

9. **Consistent interfaces:** packages should share predictable conventions for arguments, validation, outputs and documentation.

10. **Independent usability:** packages should be installable and useful independently, without unnecessary dependencies.

11. **Incremental expansion:** new packages should be introduced in response to genuine functional requirements, not simply to complete the thematic collection.

12. **Reproducibility:** workflows, configurations and outputs should support transparent and repeatable analysis.

---

## 12. Summary

Section 9 is intended to be a coherent Python ecosystem for reproducible scientific and computational analysis.

Its three core packages have complementary responsibilities:

- **Tachikoma (`tkm`)** provides the data infrastructure: manipulation, preparation, transformation, workflows and visualisation.
- **Batou (`bto`)** provides analytical computation: statistical methods, dimensionality reduction, clustering, graph analysis and conventional modelling.
- **Kusanagi (`ksn`)** provides computational intelligence: machine learning, deep learning, graph learning, embeddings, forecasting and generative AI.

**Aramaki (`amk`)** is the prospective orchestration layer, coordinating operations across packages while preserving the existing role of Tachikoma's `Workflow` class.

**Ishikawa (`ikw`), Togusa (`tgs`), Saito (`sai`) and Paz (`paz`)** remain potential future extensions for infrastructure, quality assurance, specialised algorithms and security respectively.

The defining workflow philosophy is equally important: exploratory analysis is progressively consolidated into reusable operations and configuration, leaving notebooks clean, interpretable and focused on execution and scientific interpretation.

Ultimately, Section 9 should provide more than a collection of utility functions. It should provide a consistent computational environment in which data can be prepared, analysed, modelled, visualised and orchestrated through clearly separated, interoperable components.

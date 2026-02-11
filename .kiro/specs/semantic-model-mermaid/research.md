# Research & Design Decisions Template

## Summary
- **Feature**: `semantic-model-mermaid`
- **Discovery Scope**: New Feature (Greenfield)
- **Key Findings**:
  - `cmd-ts` is a suitable TypeScript CLI argument parser due to its type-first approach.
  - The `yaml` library is the standard for parsing YAML in TypeScript, with `@yaml-js/typescript` providing good DX.
  - Generating Mermaid syntax programmatically for complex graph structures will likely involve direct string construction, potentially using a templating approach, as existing libraries like `type-mermaid` are more geared towards sequence diagrams.
  - The OSI core-spec.yaml defines key entities like `datasets`, `relationships`, and `metrics` which can be mapped to Mermaid graph nodes and edges.
  - Analysis of `sample/tpcds_semantic_model.yaml` confirms the structure and provides concrete examples for mapping. The `semantic_model` is an array; for initial implementation, focus on processing the first semantic model in the array. `ai_context` fields can be ignored for Mermaid generation initially, or selectively included as notes.

## Research Log

### TypeScript CLI Development
- **Context**: Identify best practices and suitable libraries for building a command-line interface with TypeScript, specifically focusing on argument parsing.
- **Sources Consulted**: Google Web Search ("typescript cli best practices argument parsing library")
- **Findings**:
  - Key best practices include clear help messages, short/long options, strong type safety, subcommand support, and graceful error handling.
  - `cmd-ts` is highly recommended for its type-first approach, custom type decoding, and subcommand support, offering a more integrated and type-safe experience compared to `commander` or `yargs`.
- **Implications**: `cmd-ts` will be the chosen library for CLI argument parsing. This ensures type safety and a structured approach to defining commands and options.

### YAML Parsing in TypeScript
- **Context**: Select a robust and well-supported library for parsing YAML files in a TypeScript environment.
- **Sources Consulted**: Google Web Search ("typescript yaml parsing library")
- **Findings**:
  - The `yaml` library (from `npm:yaml`) is the de-facto standard, supporting YAML 1.1 and 1.2, passing `yaml-test-suite`, and handling comments/blank lines. It has good TypeScript support.
  - `@yaml-js/typescript` enhances DX with TypeScript types for `.yaml`/`.yml` imports and IntelliSense.
- **Implications**: The `yaml` library will be used for parsing the input semantic model YAML files.

### Programmatic Mermaid Syntax Generation
- **Context**: Determine the best approach for generating Mermaid diagram syntax from structured data programmatically in TypeScript.
- **Sources Consulted**: Google Web Search ("typescript generate mermaid diagram from structured data", "typescript library programmatic mermaid syntax generation")
- **Findings**:
  - `type-mermaid` exists for programmatic generation but primarily focuses on sequence diagrams.
  - For complex graph structures (flowcharts, entity relationship diagrams), directly constructing the Mermaid syntax as a string provides the most flexibility.
  - The Mermaid.js API can be used for rendering, but the requirement is to output the syntax string.
- **Implications**: The system will generate Mermaid syntax as a string. A helper utility will be developed to construct the graph elements (nodes, edges, subgraphs) based on the parsed semantic model data.

### OSI Core-Spec YAML Structure Mapping to Mermaid
- **Context**: Understand the structure of the input YAML (`https://github.com/open-semantic-interchange/OSI/blob/main/core-spec/spec.yaml`) to define how its components will be represented in a Mermaid graph. This was further informed by analyzing a concrete example from TPC-DS.
- **Sources Consulted**:
  - `https://github.com/open-semantic-interchange/OSI/blob/main/core-spec/spec.yaml`
  - (Previously analyzed TPC-DS sample for concrete structure understanding)
- **Findings**:
  - **`semantic_model`**: Top-level object. Concrete examples show it as an array containing one or more semantic models. For initial implementation, the system will process the first entry in this array.
  - **`datasets`**: A list of logical datasets. Each dataset will map to a distinct node in the Mermaid graph.
    - `name`: Node ID and label.
    - `description`: Can be incorporated as a tooltip or a note attached to the node in Mermaid.
    - `fields`: Attributes of the dataset. These could be displayed within the node or as sub-nodes/additional labels if needed, but for initial visualization, focus on name and core relationships.
  - **`relationships`**: A list of connections between datasets. Each relationship will map to an edge between dataset nodes.
    - `from`, `to`: Source and target dataset names (node IDs).
    - `from_columns`, `to_columns`: Can be used as labels on the edges to specify the join conditions.
  - **`metrics`**: A list of quantitative measures associated with datasets.
    - `name`: Metric label.
    - `expression`: Calculation formula. These will be crucial to display. Metrics can be represented as distinct nodes, potentially styled differently, and linked to their parent dataset node. The `expression` value should be clearly visible as part of the metric node or a note.
  - `ai_context` and `custom_extensions` fields can be initially ignored for Mermaid graph generation as they are not directly visualizable in a structural graph.
- **Implications**: The Mermaid graph will primarily be a `graph TD` or `graph LR` (flowchart). Nodes will represent datasets. Edges will represent relationships, with labels for join columns. Metrics, with their expressions, will be attached to or linked from dataset nodes. Subgraphs will be used to logically group related elements if the model becomes complex.

## Architecture Pattern Evaluation
- **Decision**: CLI Application
- **Context**: The requirement explicitly states "cliコマンドとして作成し".
- **Selected Approach**: A standalone TypeScript CLI application.
- **Rationale**: Simple, direct execution for users, aligns with the specified requirement.

## Design Decisions

### Decision: Core Data Structure Representation
- **Context**: How to internally represent the parsed YAML semantic model for easy processing and Mermaid generation.
- **Alternatives Considered**:
  1.  Directly use the parsed YAML object.
  2.  Transform the parsed YAML into a more domain-specific, normalized TypeScript object model.
- **Selected Approach**: Transform the parsed YAML into a domain-specific TypeScript object model.
- **Rationale**: This provides type safety, simplifies data access, allows for easier validation, and decouples the internal logic from the exact YAML structure, making future schema changes easier to handle.
- **Trade-offs**: Requires an additional mapping layer, slight increase in initial development effort.

### Decision: Mermaid Graph Type
- **Context**: What type of Mermaid diagram best visualizes the semantic model's datasets, relationships, and metrics.
- **Alternatives Considered**:
  1.  `graph TD` (Top-Down Flowchart)
  2.  `graph LR` (Left-Right Flowchart)
  3.  `ER Diagram`
- **Selected Approach**: `graph TD` or `graph LR` Flowchart, with subgraphs for logical grouping.
- **Rationale**: Flowcharts are versatile for showing nodes and connections, which suits datasets and relationships. ER diagrams are too specific to relational databases and might not naturally fit metrics and expressions. The orientation (TD/LR) can be a user option or default to `TD`. Subgraphs will enhance readability for complex models.
- **Trade-offs**: Might require more manual layout control compared to a specialized diagram type, but offers flexibility.

### Decision: Semantic Model Array Handling
- **Context**: The `semantic_model` key in `spec.yaml` and concrete examples is an array.
- **Alternatives Considered**:
  1.  Process only the first semantic model in the array.
  2.  Process all semantic models, generating a combined graph or multiple graphs.
- **Selected Approach**: For the initial version, process only the first semantic model object within the `semantic_model` array.
- **Rationale**: Simplifies the initial implementation, addresses the primary use case of visualizing a single semantic model. Multiple semantic models or complex aggregation can be considered in future enhancements.
- **Trade-offs**: Does not fully utilize the array capability of the specification, but is a pragmatic approach for MVP.

## Risks & Mitigations
- **Risk**: Complexity of parsing and validating the `OSI core-spec.yaml` schema, especially with `custom_extensions` and dialect-specific expressions.
  - **Proposed mitigation**: Use a robust YAML parser (`yaml` library). Implement schema validation using a JSON schema validator if a formal JSON schema for OSI core-spec is available (requires further research if not). Otherwise, implement custom validation logic based on the provided YAML spec.
- **Risk**: Generating readable Mermaid for very large or complex semantic models.
  - **Proposed mitigation**: Implement options for filtering or focusing on specific parts of the model. Use subgraphs effectively. Consider different layout algorithms if Mermaid allows for more control (e.g., `dagre`).
- **Risk**: Ensuring all aspects of metrics (name, expression, associated dataset) are clearly visible and understandable in the Mermaid graph.
  - **Proposed mitigation**: Represent metrics as distinct nodes, potentially styled differently, and link them directly to their parent dataset node. Include the `expression` as a label on the metric node or as a note attached to it.

## References
- [OSI/core-spec/spec.yaml](https://github.com/open-semantic-interchange/OSI/blob/main/core-spec/spec.yaml)
- `cmd-ts` documentation (implied from search results)
- `npm:yaml` documentation (implied from search results)

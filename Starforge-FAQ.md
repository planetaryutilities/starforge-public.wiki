# Starforge Frequently Asked Questions

This FAQ provides an overview of the Starforge architecture, its relationship to SysML v2 and OpenMBEE, the role of AI, and how Starforge integrates engineering tools and data.

For installation and usage instructions, see:

- [[Starforge Setup Guide]]
- [[Starforge User Documentation]]
- [[Starforge Editions and features]]

---

# General

## What is Starforge?

Starforge is an integrated engineering environment for model-based and digital engineering.

Its goal is to reduce the effort engineers spend navigating disconnected tools, models, repositories, and data. Starforge provides a common engineering workspace in which system models, requirements, analyses, simulations, CAD, digital twins, and other engineering services can participate in connected engineering workflows.

Starforge builds on the OpenMBEE Dragon Architecture and adds:

- SysML v2 as a shared engineering backbone
- an engineering workspace for integrating data and services
- domain-specific Design Languages
- deterministic engineering and analysis services
- AI-assisted access and orchestration
- integrations with engineering tools such as CAD, simulation, requirements, and digital-twin environments

The intent is not to replace discipline-specific engineering tools. Starforge connects and orchestrates them.

---

## What problem is Starforge trying to solve?

Engineering organizations typically use many specialized tools:

- requirements management
- system modeling
- CAD
- simulation
- thermal analysis
- orbital analysis
- software development
- verification and test
- document management

These tools often contain related information, but the relationships between the information are implicit, manually maintained, or captured in spreadsheets and documents.

As a result, engineers spend significant time finding information, moving data between tools, determining which version is authoritative, rerunning analyses, and maintaining traceability.

Starforge provides infrastructure for connecting these engineering products into repeatable, traceable engineering workflows so engineers can spend more time making engineering decisions rather than operating the toolchain.

---

## Isn't Starforge basically an MLOps or DevOps platform applied to digital engineering?

There are intentional similarities.

Starforge uses architectural patterns familiar from software engineering, DevOps, MLOps, and data engineering:

- services and APIs
- automated pipelines
- orchestration
- versioned artifacts
- repeatable execution
- configuration management
- continuous integration concepts

The difference is the engineering knowledge being managed.

Starforge adds formal system models, engineering semantics, requirements, physical analyses, multi-domain digital twins, verification evidence, and engineering traceability to those platform patterns.

The goal is therefore not to invent a new kind of software platform, but to apply proven platform and automation concepts to an integrated engineering environment.

---

# SysML v2 and Engineering Semantics

## What does it mean that SysML v2 is the "semantic backbone" of Starforge?

SysML v2 provides a formal representation of the system that can be shared across engineering workflows.

For example, the same system design may participate in:

- a SysML system view
- a CAD model
- a thermal model
- an orbital simulation
- an Omniverse scene
- a verification workflow

Those domain models do not become SysML models. Instead, the SysML v2 system model provides a common system-level reference that integrations and domain-specific models can relate to.

This allows Starforge to maintain consistency and traceability between different engineering representations of the same system.

---

## Does SysML v2 automatically provide the context between different engineering tools?

No.

SysML v2 provides a formal semantic foundation, but it does not automatically discover what every object in every engineering tool means.

Context in Starforge is established through a combination of:

- the formal SysML v2 system and application-domain model
- domain-specific model libraries
- Design Language rules and patterns
- explicit mappings and transformations
- relationships in the digital thread
- identifiers and provenance where appropriate
- engineering workflows that define how information is produced and consumed

The important distinction is that SysML v2 provides a common language and model foundation on which these relationships can be defined. It is not an automatic semantic inference engine.

---

## Where does the engineering context actually live?

There is no single mechanism.

Different kinds of context are represented at different levels:

**System context**  
is represented in the SysML v2 model: structure, behavior, interfaces, requirements, parameters, relationships, and other system-level concepts.

**Domain context**  
is represented in domain-specific models and libraries such as CAD, thermal, controls, robotics, or orbital models.

**Integration context**  
is captured by mappings, transformations, interfaces, and digital-thread relationships connecting engineering artifacts.

**Workflow context**  
is captured by the engineering pipelines that define which artifacts are produced, consumed, analyzed, or verified.

**AI context**  
is a selected view of the engineering knowledge required for the task at hand. The entire engineering environment is not loaded into the LLM.

Together these provide the context needed to navigate and operate the engineering environment.

---

## Does Starforge require a large enterprise ontology or knowledge graph?

No monolithic enterprise ontology is required by the Starforge architecture.

The approach is deliberately pragmatic.

Common system-level concepts are represented formally in SysML v2. Domain-specific information remains in the appropriate domain models, libraries, and repositories. Explicit mappings and digital-thread relationships connect those artifacts when needed.

Graph technologies can be useful for querying traceability relationships, but the architecture does not depend on placing all engineering knowledge into one universal ontology.

---

## Why is SysML v2 important? Couldn't this be done with SysML v1?

Many integration concepts existed before SysML v2, but SysML v2 provides several capabilities that make this architecture significantly easier to implement:

- a formally grounded and consistent metamodel
- precise textual notation
- equivalent graphical representations
- a standardized API for model access
- extensibility for domain-specific modeling
- programmatic model creation, querying, transformation, and validation

The standardized API is particularly important because integrations do not have to depend entirely on proprietary modeling-tool APIs.

SysML v2 does not replace the surrounding engineering infrastructure. It provides a stronger formal foundation for integrating it.

---

# Engineering Workspace and Digital Thread

## What is the Starforge Engineering Workspace?

The Engineering Workspace is the working layer in which engineering information can be acquired, transformed, analyzed, validated, and propagated between engineering services.

It may contain or access:

- SysML v2 models
- engineering parameters
- analysis inputs and results
- digital-twin information
- simulation configurations
- generated artifacts
- traceability information

The workspace also separates engineering operations from the AI reasoning layer.

Deterministic engineering tools operate on engineering data in the workspace, while the AI helps the engineer locate, invoke, and coordinate those capabilities.

---

## What is a digital thread in Starforge?

A digital thread captures relationships between engineering artifacts throughout the development lifecycle.

For example:

`Requirement → System Design → Analysis → Implementation → Verification Result`

The individual artifacts may live in different authoritative repositories.

The digital thread makes those relationships explicit so that engineers can perform activities such as:

- impact analysis
- traceability analysis
- verification status analysis
- change analysis
- document generation
- qualification and audit

The goal is not simply to move data between tools. It is to preserve the relationships between the engineering information.

---

## Does every tool integration have to become a permanent digital-thread integration?

No.

Early integrations may be exploratory or change frequently as schemas, models, and workflows mature. In those cases, scripts, adapters, ETL-style transformations, or notebooks can be appropriate.

As an interface stabilizes, it can be promoted into a more persistent service or digital-thread integration.

During the September 2026 discussion, the term **data weave** was suggested for this more adaptable precursor to a stable digital-thread or data-fabric integration. This is a useful architectural concept, but it is not currently a formal Starforge component or product term.

---

## Does Starforge copy all engineering data into one repository?

No.

Different repositories can remain authoritative for different types of information.

For example:

- requirements may remain authoritative in a requirements management system
- SysML v2 system models may be managed in OpenMBEE Flexo
- CAD geometry may remain in the CAD environment
- simulation results may remain in the corresponding analysis environment

Starforge connects these sources through APIs, transformations, and digital-thread relationships.

The purpose of the engineering workspace is to make the information usable together without requiring every engineering artifact to be permanently duplicated into one application.

---

# Design Languages

## What is a Design Language?

A Design Language provides engineering concepts in the vocabulary of a particular application domain.

Instead of requiring an engineer to manually construct all of the underlying SysML v2 structures, the engineer can work with domain concepts such as:

- add a power module
- connect a payload
- deploy a radiator
- select a thruster
- perform a fuel-mass analysis

The Design Language defines the rules, patterns, interfaces, and model transformations behind those operations.

Formal SysML v2 and domain models are then constructed using those predefined rules.

The Starkit Design Language is an example for spacecraft engineering.

---

## Why use a Design Language instead of having AI directly generate arbitrary SysML?

Design Languages constrain the available engineering operations to known concepts and patterns.

This provides several advantages:

- repeatability
- consistency
- reusable engineering patterns
- domain-specific validation
- reduced dependence on modeling syntax
- deterministic model construction

The AI can interpret the engineer's intent, but the actual engineering operations can be performed by defined tools and rules.

---

# Artificial Intelligence

## What does the AI actually do in Starforge?

The AI primarily acts as an accessibility and orchestration layer over the engineering environment.

It can help an engineer:

- locate relevant engineering information
- query models
- navigate repositories
- select appropriate engineering services
- invoke analyses
- request model operations
- coordinate workflows
- summarize and present results

Instead of requiring the engineer to remember which tool, API, model, or repository contains the required information, the AI helps navigate the engineering infrastructure.

---

## Is the LLM the engineering source of truth?

No.

Starforge explicitly separates the AI reasoning layer from the engineering knowledge layer.

The AI may interpret intent and coordinate operations, but authoritative engineering computations are performed by deterministic engineering tools.

A simplified view is:

`Engineer → AI → Engineering Workspace → Engineering Tools and Models`

For example:

- the LLM can determine that a thermal analysis should be run
- the thermal solver computes the thermal result
- the system model provides system information
- validation tools validate models
- simulation produces verification evidence
- the AI presents the results to the engineer

This separation is important for reproducibility and traceability.

---

## How can AI-assisted engineering be trusted if LLMs are nondeterministic?

Trust does not depend on treating the LLM as an authoritative engineering calculator.

Starforge limits the role of the LLM and keeps engineering evidence in deterministic systems.

The general principle is:

- **AI reasons and orchestrates**
- **engineering tools compute**
- **models capture engineering information**
- **simulations and tests provide evidence**
- **the digital thread provides traceability**
- **the engineer makes the engineering decision**

This makes it possible to use conversational and agentic interfaces without making the LLM itself the source of engineering truth.

---

# Tools and Integration

## Is Starforge just a collection of Jupyter notebooks?

No.

JupyterLab is currently an important Starforge user and integration environment, particularly for:

- exploratory engineering
- Python analysis
- visualization
- integration prototypes
- custom workflows

However, a notebook is not required to implement an engineering pipeline.

The same orchestration can be implemented as services, APIs, connectors, agents, or automated workflows.

Jupyter is useful because it makes the engineering process visible and easy to experiment with, especially while an integration is being developed.

---

## How does Starforge integrate external engineering tools?

Starforge favors programmatic interfaces such as web APIs and services.

An integration typically identifies:

1. the authoritative engineering data
2. the system concepts involved
3. the mapping between the domains
4. the information that must cross the interface
5. the transformation or connector
6. the resulting traceability relationships

Starforge already includes or demonstrates integrations involving technologies such as:

- OpenMBEE Flexo
- SysML v2
- Onshape
- NVIDIA Omniverse
- Sedaro
- simulation and analysis services
- Jupyter/Python
- requirements-management systems

See [[Starforge Editions and features]] for the capabilities available in individual Starforge editions.

---

## How are multiple engineering models kept consistent?

The intent is not to manually maintain independent copies of the same engineering information.

Instead, integrations define which information is authoritative and how dependent models are generated or updated.

For example, a change to a system configuration can drive updates to:

- SysML v2 views
- CAD representations
- thermal models
- orbital models
- Omniverse visualizations
- downstream analyses

The integration pipeline determines how that information propagates.

This is similar to a software build pipeline: changing a source artifact can trigger regeneration or reevaluation of dependent artifacts.

---

# Requirements and Jama

## Can Starforge integrate requirements from Jama with SysML v2?

Yes.

The architecture supports requirements integration using APIs and model transformations, and Jama integration is listed as a Starforge capability for supported editions.

The intended pattern is for Jama to remain the authoritative source for requirements while relevant requirement information is made available to SysML v2 and other engineering workflows.

Depending on the integration maturity and deployment, this can be implemented through:

- direct API integration
- orchestration scripts
- model transformations
- intermediate formats during prototyping

Direct API-based integration is preferred for persistent operational workflows.

---

## Is Jama synchronization one-time or can it be updated?

The target architecture supports repeatable synchronization rather than treating requirements import as a one-time conversion.

An integration can detect or request updated requirements and propagate relevant changes into the engineering model.

The exact synchronization policy depends on the workflow. For example, an organization may choose to:

- automatically synchronize changes
- synchronize on demand
- notify the engineer and require approval before updating the system model

Round-trip updates from SysML v2 back to Jama are technically possible, but support for a particular round-trip workflow depends on the deployed integration and should not be assumed solely from import capability.

---

## Why would Starforge ever use CSV if APIs are available?

CSV is useful as an intermediate integration mechanism during development.

It allows mappings, transformations, update behavior, and model generation to be tested without requiring the complete production integration to exist first.

For a mature integration between systems with stable APIs, a direct API-to-API connection is generally preferred because it avoids maintaining an additional intermediate artifact.

---

# Documents and Verification

## Can Starforge combine information from different tools into an engineering document?

Yes. This is a core idea inherited from OpenMBEE.

Instead of manually copying model information into documents, a document can contain views derived from authoritative engineering sources.

For example, a design description could combine:

- requirements from Jama
- architecture views from SysML v2
- analysis results
- verification status
- tables of engineering parameters

This allows engineering documents to remain connected to the underlying models rather than becoming independent copies of engineering information.

This concept is sometimes referred to as **linked-data documents** or **transclusion**.

---

## Why not simply push every diagram and analysis result into Jama?

That is possible for some workflows, but it creates another copy of information that must be maintained.

An alternative is to leave each artifact in its authoritative engineering source and construct a document or view that brings the required information together.

For example:

`Jama Requirements + SysML Architecture + Analysis Results → Engineering Specification`

This allows the document to present an integrated engineering view without making the requirements tool responsible for storing every engineering artifact.

---

## How does verification fit into Starforge?

Verification is part of the digital-twin pipeline rather than a disconnected activity at the end of development.

Requirements can be connected to:

- verification methods
- analysis activities
- simulation scenarios
- test cases
- test results
- objective evidence

As models and designs change, affected analyses and verification activities can be identified and rerun.

The long-term objective is a continuous engineering workflow in which changes can propagate through design, analysis, and verification while preserving traceability and evidence.

---

# Current Capabilities

## Where can I see which capabilities are currently available?

See [[Starforge Editions and features]].

Examples of currently documented Starforge capabilities include:

- SysML v2 authoring and validation
- SysML v2 visualization
- SysML v2 API support
- model evaluation
- model baselining and visual diffing
- collaborative/distributed model management
- AI-assisted SysML v2 authoring
- JupyterLab integration
- Git integration
- Onshape integration
- Omniverse integration
- Sedaro integration
- requirements integration
- extensible and customizable AI agents

For instructions on using the environment, see [[Starforge User Documentation]].

---

# Knowledge Management and DEMA

## How does Starforge relate to Data Element Mapping and Analysis (DEMA)?

DEMA and Starforge address complementary parts of the Digital Thread problem.

DEMA is a methodology for discovering, mapping, and analyzing how information actually flows through an organization, down to individual data elements. It is particularly useful for identifying hidden processes, manual transfers, inconsistent terminology, duplicated information, and disconnected data flows.

Starforge and Flexo provide infrastructure for making those discovered relationships persistent, versioned, queryable, and operational.

A useful way to think about the relationship is:

**DEMA discovers the thread → Flexo manages the thread → Starforge makes the thread accessible and usable.**

DEMA itself identifies MBSE and SysML as mechanisms that can represent and manage the data elements and interconnections uncovered through the DEMA process. :contentReference[oaicite:0]{index=0}

---

## Does Starforge replace DEMA?

No.

Starforge does not replace the process-discovery and elicitation activities that DEMA provides.

DEMA is specifically designed to uncover information that may not yet exist in any formal model, including:

- undocumented data exchanges
- manual information transfers
- tribal knowledge
- inconsistent terminology
- hidden dependencies between activities
- information stored in unexpected locations

A modeling or knowledge-management platform cannot automatically discover all of this simply by connecting existing repositories.

Once those relationships are understood, however, Starforge and Flexo can help turn them into durable engineering knowledge rather than leaving them only in diagrams, spreadsheets, or process documentation.

---

## How can Flexo support knowledge management?

Flexo can serve as a version-controlled semantic knowledge and model infrastructure.

Instead of treating knowledge only as documents, Flexo can represent engineering concepts and their relationships explicitly.

For example, an organization could represent:

- engineering concepts
- data elements
- system elements
- activities
- artifacts
- requirements
- analyses
- people and roles
- authoritative repositories
- relationships between those resources

This makes the information queryable and allows relationships to be managed under configuration control.

Flexo is particularly useful where knowledge changes over time because the model and its relationships can be associated with versions, branches, and baselines.

---

## Does all enterprise knowledge have to be represented in SysML v2?

No.

SysML v2 is an important semantic backbone for engineering information in Starforge, but not every piece of enterprise knowledge has to become a SysML element.

Different domains can maintain their own representations and authoritative sources.

For example:

- requirements may remain in a requirements management system
- geometry may remain in CAD
- simulation results may remain in the analysis environment
- organizational or process knowledge may use a different semantic model
- system architecture can be represented in SysML v2

Starforge connects these sources through APIs, mappings, transformations, and Digital Thread relationships.

The objective is a **connected engineering knowledge environment**, not one universal model containing everything.

---

## How can DEMA results be represented in Flexo?

Many DEMA concepts map naturally into a semantic graph.

For example:

| DEMA concept | Possible representation |
| --- | --- |
| Functional Activity | Activity or behavior |
| Data Vessel | Artifact, document, file, or repository resource |
| Data Element | Semantic resource or model property |
| Data Element Instance | Versioned occurrence of a data element |
| Actor | Person, organization, role, or software service |
| Place where data resides | Repository or storage relationship |
| Linked Instance ID | Graph relationship |
| Manual Handling | Property of a transfer |
| Data Format | Metadata |
| Current / Improved State | Model versions or baselines |

The DEMA Data Element Level View already captures identifiers, functional activities, data vessels, predecessor relationships, formats, storage locations, actors, and whether transfers are manual. These are all concepts that can be represented explicitly rather than remaining only in a spreadsheet. :contentReference[oaicite:1]{index=1}

---

## How can Starforge help with terminology and knowledge disconnects?

DEMA has demonstrated that different stakeholders frequently use different terms for the same activities, tools, repositories, and engineering concepts.

Those terminology differences can lead to misunderstandings, errors, and additional work. DEMA provides a method for discovering these inconsistencies. :contentReference[oaicite:2]{index=2}

Starforge and Flexo can help operationalize the agreed terminology.

For example, a concept can be associated with:

- a preferred name
- alternative names
- a definition
- related system elements
- the responsible organization
- the authoritative data source
- producing and consuming activities

This allows terminology management to move beyond a static glossary and become part of the engineering knowledge environment itself.

---

## What role does AI play in knowledge management within Starforge?

The AI is primarily an accessibility and orchestration layer over the engineering knowledge.

It is not intended to become the authoritative knowledge repository.

For example, an engineer could ask:

> "Where does this parameter come from?"

or:

> "Which analyses and requirements depend on this data element?"

The AI can interpret the question, query the relevant models and repositories, follow relationships, and present the result.

The underlying knowledge remains in managed models, repositories, and deterministic engineering services.

This separation allows conversational access to engineering knowledge without making the LLM itself the source of truth.

# Additional Questions

Starforge is evolving rapidly. If something is unclear or you have an integration or architecture question that is not covered here, please open an issue in the public Starforge support repository.
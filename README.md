# Scenario_Analysis_and_Forecasting

## Evidence-Based Scenario Analysis and Forecasting Framework

Version 1.1 AgentFlow-based multi-agent realization
![RAG-SAF Framework](PIC/RAG.png)

## 1. Concept and purpose

RAG-SAF (Retrieval-Augmented Scenario Analysis Framework) is a domain-independent methodological framework for evidence-based scenario analysis and forecasting using document collections accessible through retrieval-augmented generation (RAG). It integrates documentary evidence, semantic networking, causal analysis, mathematical modeling, scenario experiments, multicriteria evaluation, expert verification, and analytical synthesis to support informed decisions.

This proposed version 1.1 extends the original RAG-SAF methodology (9 November 2026) through an executable multi-agent realization, AF-RAG-SAF 1.0, based on AgentFlow. The methodological framework defines what must be investigated and justified, while the no-code AgentFlow program defines how agents exchange information, perform operations, evaluate conditions, repeat analytical stages, and produce results. The program is expressed as a structured natural-language prompt that can be interpreted by a large language model (LLM) through an ordinary conversational interface.

The research topic and the RAG corpus are parameters rather than fixed components. Applications include information and cybersecurity, technological risks, infrastructure resilience, economic systems, public administration, international relations, and other domains in which documentary evidence and conditional assessments are needed.

The central methodological principle is that a RAG corpus provides documentary evidence, not a ready-made representation of reality. A scenario describes a possible conditional development of the system, not necessarily an event with an established probability. A recommendation must therefore follow from a traceable combination of verified evidence, explicit assumptions, justified models, comparative results, and their limitations.

## 2. Formal representation

A RAG-SAF investigation is characterized by the tuple I = (Q, D, E, GS, GC, M, P, S, A, K, X, V), where Q denotes the analytical problem; D, the retrieved document registry; E, the evidence registry; GS and GC, the semantic and causal networks; M, the mathematical or logical models; P, model parameters; S, possible development scenarios; A, alternative management actions; K, evaluation criteria; X, experimental results; and V, verification results.

The principal outputs are O = (R, C, U, PACKAGE), where R is the analytical report for the target audience, C is the set of analytical conclusions and conditional recommendations, U describes uncertainties and limits of applicability, and PACKAGE contains the research materials needed to inspect and reproduce the analysis.

The executable AF-RAG-SAF program maintains these components in a shared logical information state (STATE), supplemented by the list of information gaps (GAPS), the execution log (LOG), query lists, and iteration counters. Identifiers and versions provide a mechanism for tracing conclusions to documents, evidence, network components, models, scenarios, and experimental runs. Human decisions are recorded in the execution context and should be retained in the log.

The formal representation does not impose a specific mathematical model, scenario taxonomy, or decision criterion. These components are selected according to the analytical problem and the available evidence.

## 3. Parameterization and execution environment

Two parameters are mandatory: TOPIC, which specifies the analytical problem or research subject, and RAG, which identifies the accessible documentary corpus or retrieval interface. The other parameters configure the investigation.

| Parameter | Meaning and default |
| --- | --- |
| TOPIC; RAG | Required research topic and accessible document corpus. |
| HORIZON; AS_OF | Forecasting horizon and information cutoff date; AUTO. |
| AUDIENCE; CONSTRAINTS | Target audience and research or decision constraints; AUTO. |
| LANGUAGE | Output language; English in the English-language program. |
| EXTERNAL_SEARCH | Permission to use external retrieval; FALSE. |
| HUMAN_MODE | Intermediate human checkpoints; FALSE. |
| MAX_RAG_LOOP | Maximum retrieval rounds; 6. |
| MAX_ANALYSIS_LOOP | Maximum additional analytical refinement cycles; 3. |
| STABILITY_ROUNDS | Required stable retrieval rounds; 2. |
| OUTPUT | FULL: report and research materials. |

AUTO values are inferred from the research context and recorded as assumptions when necessary. If the topic or corpus is inaccessible, the program requests the missing information instead of simulating retrieval. External sources may be used only when enabled, with their origin clearly distinguished from the supplied RAG corpus.

The program can be submitted to an LLM through a normal text input field. Where independent agent execution, file retrieval, computational tools, and persistent storage are available, they can support the corresponding operations. Otherwise, the LLM performs the roles sequentially and provides the accessible portion of the research. Sequential role execution by a single LLM must not be equated with independent expert assessment.

## 4. AgentFlow-based multi-agent architecture

AF-RAG-SAF operationalizes the analytical process using task-specific virtual experts. Each agent receives a defined input, executes a task, and returns results to the shared state. The roles are organized into the following functional groups.

| Functional group | Agent roles and principal operations |
| --- | --- |
| Coordination | COORDINATOR вЂ” analytical problem definition, initialization, and coordination. |
| Evidence analysis | RAG_RESEARCHER, EVIDENCE_VERIFIER, EVIDENCE_GAP_ANALYST вЂ” retrieval, verification, gap detection. |
| Network analysis | SEMANTIC_ANALYST, NETWORK_ANALYST, CAUSAL_FORWARD, CAUSAL_BACKWARD, CAUSAL_VERIFIER вЂ” semantic networks and bidirectional causal analysis. |
| Model design | MATHEMATICAL_MODELER, PARAMETER_ESTIMATOR, MODEL_VERIFIER вЂ” model selection, parameterization, verification. |
| Scenario analysis | SCENARIO_GENERATOR, ALTERNATIVE_GENERATOR, CRITERIA_EXPERT вЂ” scenarios, alternatives, evaluation criteria. |
| Experiments | EXPERIMENTER, COMPARATIVE_ANALYST, SENSITIVITY_ANALYST вЂ” computations, comparison, robustness and sensitivity analysis. |
| Verification | EVIDENCE_AUDITOR, MODEL_AUDITOR, ANALYTICAL_AUDITOR, FINAL_REVIEWER вЂ” evidence, mathematical and analytical review. |
| Synthesis | ANALYTICAL_SYNTHESIZER, ANALYTICAL_EDITOR вЂ” conclusions, conclusion passports, report generation. |

AgentFlow provides declarative control structures rather than merely a collection of specialist prompts. PARAMETER and INITIALIZE define the configuration and state; AGENT invokes a virtual expert; FUNCTION applies a transformation; CONDITION selects a branch; LOOP and BREAK control iterations; LABEL and GOTO address analytical stages; HUMAN suspends the process for user input; and OUTPUT delivers results. INPUT, TASK, and RETURN specify agent interfaces.

The distinctive architectural property is controlled feedback: an evidence gap can trigger additional retrieval, a causal inconsistency can trigger network reconstruction, and a model deficiency can trigger parameter adjustment and repeated experiments. A refinement counter and a retrieval counter limit these feedback loops. The program must retain unresolved gaps when an available budget is exhausted.

## 5. Evidence-based analytical methodology

### 5.1. Analytical problem definition

The investigation begins with a decision-oriented problem statement. Define the research object, objectives, target audience, temporal and geographic boundaries, admissible actions, external conditions, assumptions, and consequences of decision error. The coordinator formulates the required claims that must be supported in order to address the research questions and generates initial search queries.

### 5.2. Retrieval and documentary evidence

RAG provides access to relevant portions of documentary collections, such as InfoStream corpora, research publications, official reports, statistical records, and regulatory documents. Retrieval is combined with metadata normalization, deduplication, source-origin identification, and extraction of atomic claims. Multiple publications derived from a single original source do not constitute multiple independent confirmations. Publication time, event time, version, and source locator should be distinguished.

Evidence items are associated with concrete document fragments and assigned explicit statuses: CONFIRMED, CONTEXT_SUPPORTED, HYPOTHESIS, CONTRADICTED, or EXCLUDED. Unresolved conflicts and counterevidence are retained. A claim should not be promoted to confirmed status solely because several virtual experts agree with it.

Evidence coverage is defined as the ratio C_E = N_supported / N_required, where N_supported is the number of required claims supported by adequate evidence and N_required is the total number of required claims. When N_required is zero or undefined, coverage is not determined. This indicator measures documentary coverage, not the probability that the claims are true. Source quality, independence, contradictory evidence, and the importance of missing claims are assessed separately.

Retrieval is iterative. The evidence-gap analyst identifies missing evidence and generates further queries. The program monitors DELTA, the number of material changes in the evidence base, including changes in claim status, contradictions, and independent confirmations. Stable rounds, retrieval limits, and remaining search options determine when retrieval stops. Stabilization does not prove corpus completeness.

### 5.3. Semantic and causal networks

The semantic network GS represents entities, events, states, processes, resources, indicators, and their documented relationships. Each node and edge has an identifier and type; each edge has a direction where applicable and references to supporting evidence. Edge weights are included only when their interpretation and calculation are justified. Network metrics may identify structural patterns and important elements but do not establish causal influence.

The causal network GC represents mechanisms through which changes in one component may influence another. It is constructed through bidirectional analysis: forward expansion from established prerequisites, events, and states toward possible consequences; backward expansion from target, critical, or undesirable states toward their prerequisites; and reconciliation of the two directions by entity, relationship type, time, and context.

Each causal relationship is assessed in terms of mechanism, direction, conditions of realization, possible delays, documentary evidence, competing explanations, and falsification possibilities. Correlation, co-occurrence, or temporal succession is insufficient to establish causality. Unsupported relations remain hypotheses and may be removed or varied in sensitivity experiments.

### 5.4. Mathematical and logical modeling

Select the simplest adequate formal representation of the problem. Possible modeling approaches include complex networks, cognitive maps, system dynamics, statistical models, simulations, agent-based models, optimization, resource models, and their combinations. The methodology does not require quantitative modeling where the evidence cannot support it.

For dynamic systems, a general representation may take the form x(t+1) = F(x(t), a(t), s(t), Оё), where x denotes the system state, a the controllable action, s the external conditions, and Оё the model parameters. The selected representation must establish variables, units, initial and boundary conditions, functional relationships, resource constraints, assumptions, and limits of applicability.

Parameters must be distinguished as measured, expert-estimated, assumed, or unknown. Expert estimates require an actual expert assessment or a documented source. Uncalibrated assumptions may be used in conditional model experiments but must not be reported as empirically established quantities. If the data or tools are inadequate, a qualitative or conditional model should be selected and its limitations disclosed.

### 5.5. Scenarios and alternative actions

Scenarios S describe external development conditions and possible trajectories of the investigated system. The scenario generator identifies a baseline and substantively different plausible conditions, such as favorable, adverse, combined, or transformative scenarios where relevant. Each scenario has a starting state, drivers, prerequisites, constraints, critical states, early indicators, transition conditions, evidence, and uncertainty.

Alternatives A describe controllable decisions and actions rather than external developments. Their representation includes objectives, mechanisms, resource requirements, costs, implementation delays, feasibility conditions, and possible side effects. A baseline alternative represents the current practice or absence of additional intervention.

Possibility denotes compatibility with known constraints, plausibility concerns the strength of the supporting assumptions and explanations, and probability requires a justified probabilistic representation or empirical basis. Scenarios are not assigned numerical probabilities solely for the purposes of ranking or comparison.

### 5.6. Criteria and scenario experiments

A domain-specific evaluation vector K(a,s) can include functional losses, recovery time, costs, resource availability, uncertainty, effectiveness, and controllability. Each criterion has a meaning, units, preference direction, acceptable limits, and an evaluation method. Weights, if required, are justified or varied within admissible ranges.

Experiments are organized over feasible scenarioвЂ“alternative pairs (s,a). The results are accumulated in X and used to construct a comparative matrix. For example, when functional loss L is the principal criterion, a robust alternative can be selected by minimizing the maximum loss across the scenarios considered. This minimax result is conditional on the selected scenario set and model; it does not establish universal optimality.

Where several criteria conflict, use Pareto analysis, explicit trade-offs, baseline comparison, sensitivity to weights, and feasibility assessment. Test the effects of parameter ranges, external conditions, resource constraints, alternative model structures, and removal of weakly supported causal links. If historical observations allow it, validate forecasting models on a held-out time interval without temporal data leakage.

Only experiments actually performed are represented as completed computational results. When execution is unavailable, a qualitative comparative matrix may be produced with a clear execution status. Conditional numerical experiments do not become calibrated forecasts simply because they yield precise numbers.

## 6. Control flow and iterative refinement

The operational cycle is defined by addressed stages in the AF-RAG-SAF 1.0 program. Each stage consumes the relevant version of the shared state and returns new or updated results.

| Program stage | Principal transformation and result |
| --- | --- |
| START в†’ TASK | Validate the input and initialize Q, STATE, and search queries. |
| RAG_ANALYSIS | Iteratively retrieve D, verify E, update GAPS, COVERAGE, and DELTA. |
| SEMANTIC_NETWORK в†’ CAUSAL_NETWORK | Construct GS and GC; return to retrieval when critical gaps can be addressed. |
| MODEL_DESIGN | Select and verify M and P; switch to qualitative or conditional modeling when needed. |
| SCENARIO_GENERATION в†’ CRITERIA_GENERATION | Construct S, A, and K; optionally obtain human approval. |
| EXPERIMENTS в†’ COMPARATIVE_ANALYSIS в†’ SENSITIVITY_ANALYSIS | Execute feasible combinations and analyze X, comparative preferences, thresholds, and robustness. |
| CRITICAL_REVIEW | Apply evidential, model, and analytical audits; route correctable defects to the relevant stage within iteration limits. |
| SYNTHESIS в†’ REPORT_GENERATION в†’ FINAL_VALIDATION | Generate C, conclusion passports, R, and final verification. |
| EXPORT в†’ END | Deliver the report and research materials, state execution status, and terminate. |
| LIMITED_RESULT | Deliver supported partial findings and the reasons that comprehensive analysis is not possible. |

When an earlier component is revised, dependent networks, parameters, experiment results, and conclusions should be updated before final synthesis. In an implementation using external AgentFlow orchestration, these dependencies can be tracked explicitly; in a prompt-only environment, this is a semantic instruction to the LLM and must be checked in the execution log.

## 7. Verification and human control

Verification covers six substantive dimensions: evidential adequacy, causal justification, mathematical correctness, scenario interpretation, analytical consistency, and communication quality. Evidence and model auditors review source traceability, evidence independence, assumptions, units, model results, and interpretation. The analytical auditor seeks contradictions, counterexamples, negative findings, and limits of applicability. The final reviewer checks that the report reflects the verified results.

Unsubstantiated principal facts, fabricated sources or computations, incorrect calculations, and conditional results represented as established facts invalidate the affected conclusions. If a defect cannot be corrected within the execution budget, it is recorded as a limitation, and unsupported conclusions are excluded rather than hidden.

Human control is implemented through three optional checkpoints: approval of the analytical task; approval of critical assumptions, parameters, scenarios, alternatives, and criteria; and approval of the final report. In autonomous mode, decisions that were not approved by a human must be documented. Completion of an automated analytical cycle does not imply human approval or authority to execute recommended actions.

## 8. Analytical conclusions and research outputs

Every important analytical conclusion is represented by a conclusion passport containing its identifier, statement, type, documentary evidence, causal foundation, model conditions, relevant scenarios, experimental results, verification outcomes, uncertainty, limits of applicability, and practical significance. A purely documentary fact may not require a mathematical model; a model-based conclusion must be traceable to the corresponding model, assumptions, scenario, and actual result.

The analytical report is intended for the target audience and presents substantive findings before methodological details. Its structure covers principal findings, problem statement, documentary evidence, semantic structure, causal mechanisms, models, scenarios, alternatives, comparative results, critical conditions, practical recommendations, uncertainty, conclusions, and references.

The associated research package contains the document and evidence registries, semantic and causal networks, model specifications and parameter tables, scenario and alternative registries, evaluation criteria, experimental results, sensitivity analysis, conclusion passports, verification records, and the execution log. Where supported, the materials can be exported in Markdown, CSV, JSON, GEXF, or GraphML, together with actually created computational code and figures. Restricted or confidential documents should not be automatically published.

The program reports COMPLETED when the analytical cycle is finished, LIMITED when only substantiated partial results are available, DRAFT_PENDING_HUMAN_REVIEW when the report awaits human verification, and HUMAN_REVIEWED when human approval has actually been received. Compatible statuses may be combined. Counts and metrics are reported only if measured; unmeasured values are explicitly identified.

## 9. Evaluation and experimental validation

The proposed framework should be assessed against conventional retrieval-augmented generation and, where appropriate, simpler single-pass analytical workflows. Comparisons should use the same corpus, analytical question, information cutoff, and permissible instrument access. Evaluation should distinguish the quality of analytical conclusions from strict compliance with the intended program execution.

| Evaluation dimension | Suggested assessment indicators |
| --- | --- |
| Evidence quality | Claim accuracy against source fragments; coverage of required claims; source independence; unsupported or fabricated citation rate. |
| Causal quality | Unsupported causal inference rate; coverage of competing explanations; expert assessment of mechanisms. |
| Scenario and model quality | Scenario diversity and plausibility; parameter provenance; baseline comparison; calibration and out-of-sample performance where relevant. |
| Decision-support value | Feasibility and robustness of alternatives; explicit trade-offs; usefulness assessed by domain experts. |
| Execution quality | Compliance with stage transitions and iteration budgets; successful state recovery; reproducibility across repeated runs. |
| Resource efficiency | Time, retrieval requests, token and computational costs, considered alongside improvement in analytical quality. |

No improvement in these indicators is assumed without empirical testing. The default iteration limits and stability settings are configurable heuristics, not validated universal thresholds. The English-language program version 1.0 supplies a concrete execution specification for such evaluation, while this framework version 1.1 describes its methodological and architectural basis.

## 10. Scientific significance and limits of applicability

The potential contribution of RAG-SAF lies in the integration of documentary evidence, bidirectional semantic and causal networking, mathematical modeling, conditional scenario analysis, multicriteria evaluation, and controlled multi-agent verification into a traceable analytical process. Its AgentFlow-based realization adds an executable natural-language control structure with explicit state, condition evaluation, iterative retrieval, and feedback between analytical stages.

The use of an LLM as a semantic interpreter of a no-code program is a design approach, not a guarantee of deterministic program execution. Strict control-flow compliance, context retention, complete corpus processing, correct calculations, and reproducibility depend on the selected LLM and its available tools. External orchestration may be required when formal state persistence, strict execution guarantees, or auditability are essential.

RAG-SAF is thus a methodological framework for the transformation of document collections into evidence-based scenario conclusions that support decisions. AF-RAG-SAF is its proposed executable multi-agent realization. The framework and program require independent experimental validation before their effectiveness can be asserted in specific application domains.

© [Dmytro Lande](https://github.com/DmytroLande), 2026.

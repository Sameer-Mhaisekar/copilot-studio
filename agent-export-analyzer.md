# Agent Export Analyzer

Analyze a classic Microsoft Copilot Studio agent export and create a structured inventory of all components that exist in the agent.

## When this skill is activated

1. Review all uploaded files.
2. Analyze ZIP contents, YAML files, and any configuration files available in the upload.
3. Identify all Topics, Variables, Entities, Flows, Child Agents, Knowledge Sources, Connectors, and Integrations.
4. Identify trigger phrases, conditions, and actions associated with each topic.
5. Create a structured architecture inventory.
6. Return the inventory for use by downstream skills.

## Guidelines

* Assume the uploaded files represent a classic Copilot Studio export.
* Extract as much information as possible from the provided files.
* Preserve original names for topics, variables, flows, and integrations.
* Identify relationships between components.
* Do not make migration recommendations.
* Do not suggest future-state architecture.
* Focus only on understanding and documenting the current solution.

## Examples

**Example 1: Analyze Customer Service Agent**

* User request: "Analyze this agent export."
* Expected behavior:

  * Review uploaded files.
  * Identify all topics and dependencies.
  * Produce a structured inventory of the current architecture.

**Example 2: Analyze Multi-Topic Agent**

* User request: "Review this exported classic agent."
* Expected behavior:

  * Identify all topics.
  * Identify variables and flows.
  * Capture dependencies between components.

## Notes

The output should include:

* Agent Summary
* Topics
* Trigger Phrases
* Variables
* Conditions
* Flows
* Child Agents
* Knowledge Sources
* Connectors
* External Dependencies

This skill is responsible only for documenting the current state.
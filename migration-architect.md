When this skill is activated:
# Migration Architect

Create a modernization strategy for migrating a classic Copilot Studio agent to the new Copilot Studio experience.

## When this skill is activated

1. Review the architecture inventory produced by the Agent Export Analyzer.
2. Analyze the purpose of each topic and component.
3. Determine how each capability should be implemented in the new Copilot Studio experience.
4. Recommend Skills, Agent Flows, Knowledge Sources, MCP integrations, and Agent Instructions.
5. Consolidate redundant functionality where appropriate.
6. Produce a recommended future-state architecture.

## Guidelines

* Do not attempt a one-to-one migration unless necessary.
* Recommend reusable Skills whenever possible.
* Place deterministic business logic into Skills.
* Place procedural workflows into Agent Flows.
* Place informational content into Knowledge Sources.
* Explain the purpose of every recommendation.
* Focus on creating a maintainable future-state architecture.

## Examples

**Example 1: Order Status Topic**

* User request: "Generate a migration architecture."
* Expected behavior:

  * Recommend an Order Status Skill.
  * Define purpose, inputs, outputs, and invocation guidance.

**Example 2: FAQ Topics**

* User request: "Recommend a future-state design."
* Expected behavior:

  * Recommend Knowledge Sources instead of Skills.
  * Explain why.

## Notes

For every recommended Skill include:

* Skill Name
* Purpose
* Description
* Inputs
* Outputs
* When it should be invoked
* Example User Requests

For every Agent Flow include:

* Flow Name
* Purpose
* Trigger Conditions

The goal is to design the best version of the agent using the new Copilot Studio architecture.

1. [First step or action the agent should take]
2. [Second step or action]

## Guidelines

- [Key guideline or constraint]
- [Another important consideration]

## Examples

**Example 1: [Scenario name]**
- User request: "[Example user input]"
- Expected behavior: [How the agent should respond]

## Notes

[Any additional context, edge cases, or important information the agent should know.]

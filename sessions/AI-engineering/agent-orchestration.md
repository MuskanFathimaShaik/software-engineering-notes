# Agent Orchestration

## 1. What is Agent Orchestration?

Agent orchestration is a way of designing AI systems where one central agent coordinates multiple specialized worker agents to complete tasks.

Instead of one mega-agent doing everything, responsibilities are divided among narrow-scope agents.

## 2. Orchestrator–Worker Pattern

### Orchestrator Agent

Responsible for:

- Receiving and collecting tasks.
- Classifying task types.
- Selecting the appropriate worker.
- Routing tasks to workers.
- Reviewing results and deciding the next action.
- Escalating uncertain situations to a human.

### Worker Agents

Specialized agents responsible for specific tasks.

Examples:

- Bug Fixer: reproduces test failures and suggests patches.
- Refactorer: improves code style and updates deprecated APIs.
- Doc Writer: updates README files and adds usage examples.
- Infra Agent: handles dependency updates, CI pipelines and configuration migrations.

## 3. Advantages

**Composable**

- New specialized agents can be added easily.
- The orchestrator can route tasks to new workers.

**Safer**

- Each worker has a limited responsibility.
- Mistakes have a smaller potential impact.

**Debuggable**

- Smaller tasks and focused logs make failures easier to investigate.
- It is easier to identify which agent caused a problem.

## 4. Example Workflow

1. Orchestrator watches GitHub issues through the API.
2. Collects new issues into an inbox.
3. Classifies each issue.
4. Routes it to the appropriate worker.
5. Worker investigates and prepares a pull request.
6. Orchestrator checks metadata and test results.
7. It assigns reviewers, proceeds according to permissions, or escalates to a human.

## 5. How to Start

Begin with two agents:

- Orchestrator: watches issues and routes tasks.
- Bug Fixer: handles simple linter issues.

Expand gradually by adding specialized workers for test failures, runtime errors, documentation and refactoring.

## 6. Key Terminology

- **Orchestrator:** Central coordinator of agent workflows.
- **Worker Agent:** Specialized agent that performs a specific task.
- **Routing:** Assigning a task to the appropriate worker.
- **Composable:** Ability to add or replace components without redesigning the whole system.
- **Blast Radius:** Potential impact of a failure.
- **Human Escalation:** Asking a person to review or decide when an agent is uncertain.

## Staff+ Mindset

Design agent systems as coordinated workflows rather than independent, unrestricted AI agents.

Start simple, give workers narrow responsibilities, make results observable, limit permissions and expand only when the system needs additional capabilities.

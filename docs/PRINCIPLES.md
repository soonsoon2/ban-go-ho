[English](PRINCIPLES.md) | [한국어](PRINCIPLES.ko.md)

# How BGH works

BGH is a knowledge base for healthy AI agent use. Its guides combine a task, a bounded check, evidence you can understand, and a next step you choose. These principles apply to desktop apps and CLIs.

## First, choose who may work on your PC

For this first edition, BGH considers only **official agents published directly by OpenAI, Anthropic or Google** eligible to work on your PC. A third-party app that advertises GPT or Gemini falls outside that scope. Even with an official app, you decide which folders it may open and what it may change.

## 1. Check something observable

Start with a concrete question, such as whether a required tool can run. State the check, its expected result, and its limits. An agent's explanation alone is not evidence that a setting or protection works.

## 2. Agree on a small scope

Use your own device or an environment you are authorized to test. Select the workspace and information needed for the task. Do not scan an entire home directory or collect unrelated files. Security exercises belong in an explicitly authorized, isolated practice environment with fictional data.

## 3. Inspect before changing

Begin with read-only checks. Before an installation or change, explain what will change, why, any cost or external data transfer, and how to stop or recover. Repairs, deletion, permission changes and publication must follow the user's explicit choice; a finding does not authorize them.

## 4. Keep control and protect information

Use the agent app's actual permission and approval controls. Check how to cancel before starting. A guide, prompt or skill is an instruction, not a technical security boundary. If a required protection cannot be verified, stop the affected check instead of weakening it.

Do not collect passwords, API keys or raw private logs for a first check. Return only the necessary findings; omit personal paths and identifiers. Review any proposed sharing before sending it.

## 5. Separate evidence from uncertainty

Label results **observed**, **needs attention**, **unknown**, or **not checked**. Explain the evidence, impact and next action. A missing value is not a pass. One successful check does not establish whole-device safety or compatibility with every environment.

## 6. Make effects and limits visible

If an external agent runs or explains a check, its provider may receive the output. Its account requirements, fees, permissions and data-retention rules are separate from BGH. Terminal history can also retain displayed results.

## Before finishing your first session

- [ ] I know what was checked, what was left unknown, and the permitted scope.
- [ ] I know how to stop the agent and have checked the relevant app controls.
- [ ] I have chosen the next action and reviewed any change, cost or sharing it needs.

[First session on Windows](WINDOWS_FIRST_RUN.md) · [Guide 01: Agent Environment Check](../guides/01-agent-environment-check.md) · [Home](../README.md)

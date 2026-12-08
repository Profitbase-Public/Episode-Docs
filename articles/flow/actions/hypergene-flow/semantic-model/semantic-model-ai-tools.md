# Semantic Model AI tools

Enables AI agents to query and analyze data from a Flow [Semantic Model](../../../semantic-models/overview.md). Use it to answer questions, generate reports and provide insights into business or financial information. Typical use cases include generating board reports and answering questions such as "What were our top 5 performing products in the last 2 quarters?"

**Examples**  
1) Create an AI chat that lets users run data analysis using natural language.
2) Periodically run Flows that analyze data and generate reports that can be shared within your organization.

![Semantic Model AI tools connected to an AI Agent Skill](/images/flow/semantic-model-ai-tools.png)
**Example** ![Example](/images/strz.jpg)   
The example above shows how to create a simple AI Agent chat backend that can answer questions from a semantic model.

<br/>

## Properties
| Name                | Required | Description |
|---------------------|----------|-------------|
| Semantic model      | Yes      | The ID of the semantic model. Can be hard coded, resolved from a variable, or selected from available Semantic models in the Workspace using the property editor. |
| Disable user context forwarding | No      | Defaults to `false`. A Flow can be executed in a user context, for example from an AI chat interface or a button in a web application. By default, the user context (logged-in user id) is passed to the semantic model so data access permissions are applied. If for some reason you want to turn this off, set this property to `true` (check the checkbox). |
| Tools variable name | Yes      | The name of the variable that returns the tools collection to the AI agent. Only change this if other variables in the Flow have the same name. |
| Disabled            | No       | Specifies whether to disable the action. When disabled, its tools are not provided to the AI agent. Used for testing / debugging when you want to disable the tools without removing the node from the Flowchart.|

<br/>

## How to use
Connect the Semantic Model AI tools action to the `Tools` port of any of the following nodes to let them query and analyze data from a Flow [Semantic Model](../../../semantic-models/overview.md):

- [Harness AI Agent](../../agents/harness-ai-agent.md#tools)
- [Tools AI Agent](../../agents/tools-ai-agent.md)
- [Microsoft Foundry Chat completion](../../azure-ai/chat-completion.md)
- [Microsoft Foundry Streaming Chat completion](../../azure-ai/streaming-chat-completion.md)
- [Open AI Chat Completion](../../openai/chat-completion.md)
- [Open AI Streaming Chat Completion](../../openai/streaming-chat-completion.md)
- [Anthropic Chat Completion](../../anthropic/chat-completion.md)
- [Anthropic Streaming Chat Completion](../../anthropic/streaming-chat-completion.md)
- [Google VertexAI Chat Completion](../../google-vertexai/chat-completion.md)
- [Google VertexAI Streaming Chat Completion](../../google-vertexai/streaming-chat-completion.md)

If you're building an agent that should handle many types of scenarios, we recommend using [AI Agent Skills](../../agents/ai-agent-skill.md). Connect the Semantic Model AI tools action to the [Scripts port of the skill](../../agents/ai-agent-skill.md#scripts), as shown in the example above.

> [!NOTE]
> Use only one Semantic Model AI tools action with an AI agent or chat completion. The tool names provided to the AI are the same for every semantic model, even when the models have different metrics and datasets. Providing several sets of identically named tools will most likely confuse the AI.  
> If two semantic models cover clearly distinct domains (for example operational and financial data), you can experiment with separate [AI Agent Skills](../../agents/ai-agent-skill.md), each with a clear description of what the skill helps with.

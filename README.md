# ReAct Prompt

> A practical guide to the **ReAct (Reason + Act)** prompting technique for building more capable AI agents.

## Overview

ReAct (Reason + Act) is a prompting framework that enables large language models (LLMs) to alternate between **reasoning** and **taking actions**. Instead of producing a single answer immediately, the model can think through a problem, interact with external tools, observe the results, and continue reasoning until it reaches a final answer.

This repository provides:

* 📖 An introduction to the ReAct prompting paradigm
* 📝 Prompt templates
* 💡 Practical examples
* 🛠️ Agent implementation ideas
* 🚀 Best practices and common pitfalls

---

## What is ReAct?

ReAct combines two complementary abilities:

* **Reasoning** – Breaking down complex problems into intermediate steps.
* **Acting** – Calling tools such as search engines, APIs, calculators, databases, or custom functions.

A typical ReAct workflow looks like this:

```text
Question
    ↓
Thought
    ↓
Action
    ↓
Observation
    ↓
Thought
    ↓
Action
    ↓
Observation
    ↓
Final Answer
```

This iterative process allows models to solve problems that require external information or multiple reasoning steps.

---

## Example Prompt

```text
You are an AI assistant that uses the ReAct framework.

For each task:
1. Think about the problem.
2. Decide whether an action is needed.
3. If needed, perform the action.
4. Observe the result.
5. Continue reasoning.
6. Return the final answer.

Question:
{user_input}
```

---

## Example Interaction

```text
Question:
What is the capital of the country with the largest population in Africa?

Thought:
I need to identify the most populous African country.

Action:
Search("largest population in Africa")

Observation:
Nigeria has the largest population in Africa.

Thought:
Now I know the country.

Action:
Search("capital of Nigeria")

Observation:
The capital is Abuja.

Final Answer:
Abuja.
```

---

## Repository Structure

```text
.
├── prompts/
│   ├── basic.md
│   ├── tool_use.md
│   └── advanced.md
├── examples/
│   ├── search_agent.md
│   ├── calculator.md
│   └── coding.md
├── docs/
│   ├── theory.md
│   └── best_practices.md
└── README.md
```

---

## Use Cases

ReAct prompting is useful for:

* AI agents
* Tool-using assistants
* Retrieval-Augmented Generation (RAG)
* Web search agents
* Code assistants
* Research assistants
* Data analysis workflows
* Multi-step planning tasks

---

## Best Practices

* Keep reasoning concise.
* Use actions only when necessary.
* Verify observations before continuing.
* Avoid unnecessary tool calls.
* Clearly separate reasoning from actions.
* Limit reasoning loops to prevent infinite iterations.

---

## Advantages

* Better multi-step reasoning
* Improved factual accuracy
* Easier debugging
* Transparent decision-making
* More reliable tool usage
* Better performance on complex tasks

---

## Limitations

* Higher latency due to iterative reasoning
* Increased token usage
* Requires reliable external tools
* May produce unnecessary reasoning if prompts are poorly designed

---

## References

* Yao et al. (2022), *ReAct: Synergizing Reasoning and Acting in Language Models*
* Prompt engineering guides and agent design literature

---

## Contributing

Contributions are welcome!

You can help by:

* Adding new prompt templates
* Improving examples
* Fixing documentation
* Sharing real-world agent workflows

Please open an issue or submit a pull request.

---

## License

This project is licensed under the MIT License.

---

## Acknowledgments

Thanks to the researchers and open-source community for advancing prompt engineering and AI agent design.

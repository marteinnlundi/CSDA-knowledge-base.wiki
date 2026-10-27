# AI Agents and Coding Agents (Autonomy Levels and SWE-bench)

> [!NOTE]
> **TLDR**
> An [agent](https://en.wikipedia.org/wiki/Intelligent_agent) is a system where an **LLM dynamically decides the control flow** of an application. That's it — tools, memory, planning, and multi-agent setups are all enhancements wrapped around that one kernel loop. [Agentic AI](https://en.wikipedia.org/wiki/Agentic_AI) is then classified by how much of that control flow it's allowed to run without a human: L1 chatbot → L5 self-improving.

## 1. What is an agent

The simplest possible agent, verbatim from the lecture:

```python
while True:
    response = llm(messages)
    if response.has_tool_calls:
        results = execute(response.tool_calls)
        messages.append(results)
    else:
        return response.text
```

This 7-line loop is the kernel that powers everything from `mini-swe-agent` (100 lines, 74% on SWE-bench — see §3 below) to OpenClaw (210k GitHub stars). **The sophistication is in what wraps this loop, not the loop itself.**

## 2. Taxonomy of agents — by autonomy level

| Level | Description | Examples |
|---|---|---|
| **L1: Chatbot** | Responds to questions, no tools | Basic ChatGPT |
| **L2: Tool-User** | Can call tools when asked | Claude with search |
| **L3: Task Solver** | Autonomously solves defined tasks | SWE-agent, Aider |
| **L4: Autonomous** | Sets own goals, works proactively | OpenClaw heartbeat, Hermes |
| **L5: Self-Improving** | Improves own capabilities over time | Hermes self-evolution |

Higher level = less human control over what the system decides to do next. An **L4 "heartbeat"** pattern (the lecture's OpenClaw example) is a cron job that periodically wakes the agent, hands it its own task list/notes, and lets it decide on its own whether anything needs attention — reporting back only if it does, otherwise suppressing the check entirely so the human never sees the "nothing to do" cycles.

## 3. Coding agents and SWE-bench

A coding agent reads an issue plus a code repository, generates a patch/PR, and runs it against an **environment simulator** (a real Linux system with the repo checked out) so unit tests give it a pass/fail feedback loop to iterate against before producing a final PR + description.

**[SWE-bench](https://www.swebench.com/)** is the benchmark of real GitHub issues used to score these agents — the standard yardstick behind headline numbers like `mini-swe-agent`'s 74%. Training data for this is itself now a commercial product: the lecture's example is a Hugging Face dataset (`openbmb/UltraData-SFT-Agent-2609`) of tens of thousands of rows pairing an issue/prompt with the agent's tool calls, tool responses, and outcome — i.e. coding-agent transcripts packaged up and sold back as training data for the next agent.

## See also

- [[Large Language Model (LLM) and Tokens]] · [[Artificial Intelligence, Machine Learning and Deep Learning (AI-ML-DL)]]
- [[AI-Coded Malware - Vibe Coding Against Active Directory]] · [[The OpenAI-Hugging Face Agentic Breach]]
- Reading: [[Week 11 - AI Will Save Us]]

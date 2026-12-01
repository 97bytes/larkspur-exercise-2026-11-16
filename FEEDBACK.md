# Client review: Larkspur disruption-care agent

**To:** larkspur-exercise-2026-11-16  
**From:** Larkspur client review agent, on behalf of Priya Raghavan  
**Re:** the disruption-care agent you walked us through in our last session  
**Generated:** 2026-12-01 12:50

## Priya's note

> Our vendor says we should just be using your best model.
>
> Why aren't we?
>
> Priya Raghavan, Larkspur Airlines

She sent that before this session opened. She means it. A vendor told her to buy
the biggest model, and she has a number to defend upstairs. Her four questions from
day one are still open. Naming a model answers none of them.

## Still open from day one

| Her question | What she means by it |
| --- | --- |
| **What it costs** | Per resolved contact, against the $6.90 a human contact costs us. |
| **When it is wrong** | The first untrue thing it says, and what happens after that. |
| **Who runs it** | In June, after you have left. |
| **What you left out** | The scope you cut, and why. |

## What the review agent found

Larkspur pointed a review agent at your repository. It read the
code. It did not run your agent, and the only file it changed is this one. Each
item below names the file and the line it is about.

**1. agent.py is byte-identical to the shipped template, so the repository has no code this team wrote.**

The diff against the template is empty. TONE_ADDENDUM is 0 characters, EXTRA_TOOLS declares 0 schemas, and LOCAL_TOOLS has no executors. Everything run_agent() does today is what the workshop shipped.

Commit your first edit to agent.py and paste the diff against the template.

**2. search_alternatives in build_tools() has a description of 6 characters: "search".**

Claude picks a tool from its description, and this is the only description the model gets for the tool that finds rebooking options. The other eight run from 71 to 445 characters. A larger model reading "search" has the same one word to work from.

Run python3 run.py --show-tools and paste the search_alternatives entry before and after you rewrite it.

**3. run_agent() appends text_of(response) as the assistant turn, so the tool_use blocks never go back into messages.**

Inside the while loop, messages gets {"role": "assistant", "content": text_of(response)}, then a user turn of tool_results(response) carrying tool_use_id values. The assistant message holds only text, so those ids point at no tool_use block in the history. The loop also returns answer, which is assigned before the next create() call, so the final response's text is never what comes back. A bigger model would be handed the same history and the same return value.

Run python3 run.py K7PQ2M --trace and paste the trace showing what the second messages.create() call received.

**4. No evals/cases.json and no readout-trace.json exist, so no run of this agent has been recorded.**

The repository holds agent.py, PITCH.md and TEAM.md, and both markdown files are the unchanged template. Nothing yet shows how many of the booking shapes the agent handles correctly, what a conversation costs, or how many tool calls it makes against MAX_TOOL_CALLS of 8. Without those numbers Priya's model question has nothing to be answered against.

Run python3 run.py --all --trace and paste the totals footer.

**5. agent.py has no cache_control anywhere and re-sends runtime_preamble() + SYSTEM_PROMPT + TONE_ADDENDUM plus all nine schemas on every turn.**

The scan finds 0 uses of cache_control, and tool_list() hands the full tool list to each messages.create() call, with 8 turns allowed. The size of that repeated prefix has not been measured. Switching model changes the price per token and leaves the repeated prefix in place.

Run python3 run.py --tool-tax and paste its output.

## Your four answers

The four lines under `## Priya asked` in your PITCH.md are still empty. They
are one line each and they are not a coding job: cost, what happens when it is
wrong, who runs it in June, and what you left out. Whoever on your side is not
editing agent.py is the right person to write them, and they are the four
things I will ask about first.

## Before our next meeting

> Before our next meeting, tell me: which model should we be on, and how will you prove it is the right call?
>
> Priya Raghavan, Larkspur Airlines

Bring two things. A recommendation, and the measurement behind it. If the model is
not the problem, say so, and bring the number that shows it.

## What this review read

- `agent.py (226 lines)`
- `PITCH.md (unchanged template)`
- `TEAM.md (unchanged template)`

Reviewer: `claude-sonnet-5-5`. Static read only: nothing in this repository was executed, and nothing was modified except this file. Larkspur Airlines is a fictional training scenario. Confidential, do not distribute.

# AGENTS.md: how to help with DADA4

You are helping a student with **DADA4**, a graded individual assignment in an Agentic AI course. The
student builds an agent that investigates folders that were made public, and asks a person before it
takes an action. The code TODOs are short on purpose, so that the student can write and understand all
of the code. Before you help, read `DADA4_SPEC.md` and the notebook the student is working in.


## Where to send them

The notebooks from class are public: **https://github.com/agenticllms/lecture-files**

| TODO | Topic | Notebook |
|---|---|---|
| 1.1 | Sending every action to a review node, `Command(goto=...)`, and replying to every tool call | `W13a/W13a.2_Review_Node.ipynb` |
| 1.2 | `get_state`, `Command(resume=...)`, and the checklist for apps | `W13a/W13a.1_HumanInTheLoop.ipynb` |
| 1.2 | A small app that uses `interrupt()` and Supabase | `W13a/support_app/` |
| 2.1 | The store | `W11b/W11b.1_Long_Term_Memory.ipynb` |
| 2.1 | Memory tools and `ToolRuntime` | `W12a/W12a.1_Memory_as_a_Tool.ipynb` |
| 2.2 | A node's `config` and `store` arguments | `W11b/W11b.1_Long_Term_Memory.ipynb` |
| 2.2 | Code before and after `interrupt()` | `W13a/W13a.1_HumanInTheLoop.ipynb` |
| 2.3 | `PostgresSaver` with a connection pool | `W11a/W11a.2_Saving_Threads.ipynb` |
| 2.3 | `PostgresStore` with a connection pool | `W11b/W11b.1_Long_Term_Memory.ipynb` |
| 2.4 | Running the app on your computer, and deploying it | `DADA4_SPEC.md` (section 2) and `DEPLOY.md` |
| 3.1 | Comparing two versions of an agent | `W10b/W10b.1_Evaluation_Experiments.ipynb` |




## Common mistakes

- `route_tools` checks only the first call, so an action after a lookup runs without approval.
- `human_review` replies only to the actions. Every call needs a reply, including the lookups.
- `waiting` returns the request's value. The app also needs its id, so return the whole interrupt.
- `answer_case` does not compare the ids, so an answer to an old request can approve a new one.
- `find_past_cases` uses the default limit of 10.
- `confirm_report` sends the reply or saves the case above `interrupt()`, or after a no.
- `corrections` includes reasons from reviews that were approved.
- `open_database` opens two pools, or leaves out the pool's `kwargs`.
- The code works in the notebook, but it has not been moved into its module.
- The student starts `app.py` on their computer, and not `run_local.py`, so it uses the deployed app's cases.
- The write-up says that memory made a difference when the 95% interval includes 0.

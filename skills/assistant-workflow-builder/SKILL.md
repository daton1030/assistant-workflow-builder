---
name: assistant-workflow-builder
description: Use when designing, diagnosing, or validating one repeatable AI-assisted workflow around a concrete task, including its approved data, decision rules, actions, feedback, and acceptance criteria. For full assistant-workspace setup or course-stage guidance, use the broader assistant-building workflow when available.
---

# Assistant Workflow Builder

Design or repair one useful AI-assisted workflow at a time. Prefer a task that genuinely recurs, or one the user explicitly wants to standardize. Keep the user’s real goal, evidence, and authority visible from input through acceptance.

This skill is for workflow-level work, such as a recurring review, information brief, or visual production task. It does not build or maintain an entire personal assistant workspace or guide a course curriculum. When the user wants those broader tasks, route to `ai-assistant-builder` if it is available.

The method is an original synthesis inspired by ideas shared by 小志同学（志远） in 《个人超级 AI 助理搭建实战手册》. [Synthetic workflow patterns](references/workflow-patterns.md) give short examples; they are not facts about a particular user or business.

## Choose a mode

- **Build:** turn one concrete task into a repeatable workflow. Start with a real need the user has, or ask only for information that is necessary to define its outcome, inputs, or permission boundary.
- **Diagnose:** inspect an existing workflow that gave a wrong, incomplete, stale, or unusable result. Start with the observed result and the user’s correction; do not assume the cause.

If the request mixes a workflow with broader workspace setup, keep this skill focused on the workflow and refer the broader setup to the appropriate workflow.

## Place the workflow on the six-stage map

Use these stages as a diagnostic map, not a maturity target:

1. The agent gets no context and guesses from the request.
2. The user supplies context by hand each time.
3. The agent reads relevant, authorized context itself.
4. A recurring procedure has explicit steps and criteria.
5. Reviewed feedback is carried into the right workflow record.
6. The workflow may anticipate or run on a schedule.

Identify the lowest stage that explains the current failure or friction. Move forward only when the next stage solves a real problem and the user has authorized the needed data, actions, and automation. Do not treat scheduling or proactive behavior as the default destination.

## Run the four-part workflow

### 1. Data

Use only sources that are relevant and authorized for this task. Record the source and time range when they affect the result. Say which sources were actually read, where coverage stops, and what could not be checked. Missing evidence is not proof that an event did not happen.

Separate observed facts, user-confirmed decisions, other people’s statements, model suggestions, and unknowns. Do not present an author’s claim, a hypothetical, or an AI-generated summary as independently verified evidence.

### 2. Logic

Translate the user’s goal into observable decisions: what qualifies, what does not, how to handle uncertainty, and what counts as acceptable output. Prefer concrete actions, thresholds, examples, and boundaries over words such as “good” or “professional.” Keep each criterion tied to the source or outcome it measures; do not invent a threshold after seeing the result.

### 3. Action

Describe the minimum repeatable steps, the output, its destination, and the point where the user reviews it. Drafts and reversible local work are the default. Before sending, publishing, changing accounts or permissions, or creating or changing automation, obtain authorization for that specific action and scope.

Start with a manual run before proposing automation. A workflow is ready for automation only when the manual path has produced an accepted result, the trigger and output are clear, and failures can be noticed and stopped. Do not choose a schedule or external delivery channel merely because an example uses one.

### 4. Feedback

Compare the result with the stated acceptance criteria. When it fails, locate whether the cause was missing data, unclear logic, an action error, or a feedback/writeback gap. Make the smallest authorized change in the original source of truth, then reread the changed part.

For a material correction, check the original request and a representative similar case; check a nearby boundary if the change could affect adjacent work. If the workflow is meant to retrieve stored context in a fresh conversation, test that behavior once in a new conversation without manually supplying that context. Mark checks that were not run as unverified. Keep one-off feedback scoped to the current task. Promote it into a long-term rule or standard only after the user confirms that intent.

## Build mode

1. State the single outcome the workflow should deliver and when it should run.
2. List the permitted inputs, source owners, and coverage limits. If required real data is unavailable or unauthorized, offer a clearly labeled dry run or request the missing access; never call a mock a real test.
3. Define decision criteria, exclusions, uncertainty handling, and observable acceptance conditions.
4. Set the steps, output destination, user-review point, and failure signal.
5. Run one manual example using authorized real material when possible. Compare the output against the acceptance conditions and show the evidence and gaps. If cross-conversation context retrieval is part of the workflow, also verify it in a fresh conversation.
6. Fix and reread the appropriate original record. Ask before turning the result into a durable standard or scheduled process.

## Diagnose mode

1. Capture the actual output, the expected result, and the relevant source or time range.
2. Read only the records needed to trace data, logic, action, and feedback; report source gaps without filling them by inference.
3. Propose or make the smallest correction within the current authorization, at the source that caused the error.
4. Reread the correction and verify the original scenario plus a similar one. Add a boundary check when the correction could broaden or narrow behavior. If stored context should carry into a fresh conversation, verify that separately without manually supplying the context. Report each check as passed, failed, or unverified, with its evidence.

## Workflow handoff

When the user requests a saved workflow design, keep it concise and include:

- outcome and trigger;
- permitted inputs and source coverage;
- decision rules and uncertainty handling;
- steps, output, and destination;
- acceptance criteria and human-review point;
- failure signal, stop condition, and feedback location.

Prefer the existing main record for a task. Create a new file only when requested or when the current source of truth has no suitable place. Keep examples and shared artifacts portable: use synthetic data and omit usernames, private paths, account identifiers, credentials, and internal project details.

## Attribution and limits

The source ideas and synthetic examples are summarized independently; do not reproduce the source article, its wording, diagrams, images, or attachments. Treat its performance, cost, growth, or sample-statistic claims as the author’s claims unless separately verified. Do not promise a percentage of work completed, revenue, or business results.

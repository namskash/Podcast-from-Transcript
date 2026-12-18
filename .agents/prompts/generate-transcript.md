---
description: Create a podcast transcript from a topic and source material
argument-hint: "[topic or source]"
---

Use the `podcast-transcript-builder` skill for transcript-format and speaker-characterization requirements.

## Workflow

1. **Topic and source material**
   - Use the user’s supplied request `${@}` as the starting point.
   - If the request does not specify a topic, consider the previous session context and infer the topic when it is obvious. State the inferred topic in the next question; ask the user to clarify if it is not obvious.
   - Accept pasted material, file paths, URLs, or a topic to research.
   - Read supplied local files and use provided source material as the factual boundary.

2. **Follow-ups and focus areas**
   - Ask one concise follow-up about goals, focus areas, exclusions, or must-cover points. Ask only what is needed and allow “no preference.”
   - Batch this follow-up with the configuration questions in step 3 rather than waiting for a separate answer. If defaults are selected, ask it with any necessary topic clarification before drafting.

3. **Configuration pit stop**
   At the start of this step, run:

   ```bash
   python .agents/scripts/choice_history.py begin
   ```

   Use the exact returned temporary stage-file path in every subsequent staging and persistence command. Call this path `STAGE_FILE` in the workflow below. Stage custom selections there; do not update the persistent history during the questions.

   Present two options:
   - **Go with defaults** — apply all defaults and proceed directly to transcript generation.
   - **Decide each one** — ask the configuration questions below together.

   The initial defaults-or-custom choice may be asked separately. Batch all other questions together, or in batches of at least five questions. If the `questionnaire` tool is available, use it for selection questions (up to five per call); otherwise present the batch together and wait for one reply. Combine related fields into a single question where needed to fit the tool limit, and do not wait for answers one by one. Ask a smaller follow-up batch only when clarification is genuinely necessary.

   Before presenting the batch, run this for each relevant choice key:

   ```bash
   python .agents/scripts/choice_history.py list <choice-key>
   ```

   Offer the returned choices sorted by usage count, along with the default. Do not add a separate Custom option; when using the questionnaire, its Other option handles free-text answers. Do not stage a default selection. After receiving the batch answers, stage each non-default selection:

   ```bash
   python .agents/scripts/choice_history.py stage <STAGE_FILE> <choice-key> "<selected value>"
   ```

   Use these questions and defaults:

   1. **How long should the podcast be?**
      - Options: short (about 2–3 minutes), standard (about 5 minutes, **default**), extended (about 10 minutes), or long (about 20 minutes)
      - Choice key: `podcast_length`

   2. **What speaker setup would you like?** Combine count, labels, and each speaker’s personality in one question.
      - Default: 2 speakers, `Coach` and `Engineer`, with distinct, natural personalities suited to the topic (a curious, encouraging Coach and a precise, analytical Engineer).
      - Offer saved choices where practical and allow a free-text setup for 1, 2, or 3 speakers. Stage non-default values separately under `speaker_count`, `speaker_labels`, and `personalities` as applicable.

   3. **What is the transcript’s humor level?**
      - Options: none, light (**default**), playful, or frequent
      - Choice key: `humour_level`
      - If one speaker is serious and another humorous, put jokes primarily in the humorous speaker’s dialogue.

   4. **What references, metaphors, or comparisons should be used?**
      - Use a multi-select question when the questionnaire supports it.
      - Options: none (**default**), or individual references such as cricket, Linux, badminton, painting, or Rubik’s Cube.
      - If multiple references are selected, stage each reference as a separate value under `references`; never stage the combined selection as one value.
      - Choice key: `references`

   Humor and reference selections are preferences, not quotas. Skip any joke or reference that doesn’t fit naturally; choosing one does not require forcing it into the transcript.

4. **Draft**
   - Build a clear episode arc around the topic and focus areas.
   - Write responsive, human-like dialogue shaped by each speaker’s personality. Let the exchange respond to what was just said, but don’t force a reaction, question, or follow-up into every turn; these are options, not a turn-by-turn recipe.
   - Vary turn length, break up long explanations, and use spoken phrasing and sentence fragments where natural.
   - Use Socratic questioning to explore important ideas, not just introduce explanations. Ask one focused question at a time; let the response shape the next question. Probe assumptions and ask why or how until the discussion reaches relevant fundamental principles, then use those principles to reason back toward the original idea. Let speakers work through the reasoning rather than immediately supplying the conclusion; use hints, narrower questions, or concise explanations when needed. For a solo speaker, use self-questioning. Keep the exchange natural and avoid forcing questions into every turn.
   - Define unfamiliar terms and concepts before using them as building blocks for further explanations. Order explanations from prerequisites to dependent ideas, using plain-language bridges where helpful.
   - Use humor and references only when they fit naturally and clarify or enrich the discussion. Skip anything that feels forced, confusing, or distracting, regardless of the selected humor level or reference preferences.
   - Mark every humor bit with a standalone `<!-- HUMOR -->` line.

5. **Save and validate**
   - Save only under `./transcripts/<slug>.md`.
   - Do not overwrite an existing transcript without confirmation.
   - Run:

   ```bash
   python .agents/skills/podcast-transcript-builder/scripts/validate_format.py ./transcripts/<slug>.md
   ```

   - Fix every validation error and run the validator again.
   - Persist the staged custom choices only after the transcript has been successfully saved and validated:

   ```bash
   python .agents/scripts/choice_history.py persist <STAGE_FILE>
   ```

   - Report the final saved transcript path and any important assumptions.

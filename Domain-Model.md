This domain model represents a goal-tracking system designed to break down high-level ambitions into actionable milestones, daily tasks, and measurable progress, accompanied by reflective journaling.


# Domain Entities

**User:** The individual creating the goals and tasks.

**Goal:** A high-level, time-bound objective.

**Milestone:** A significant accomplishment , or phase completion.

**Task:** Specific, actionable steps required to achieve milestones.

**ProgressMetric:** Quantitative or qualitative data tracking completion (e.g., wordsWritten, vocabularyLearned, lessonsCompleted, phaseCompleted, milesRan, averagePace).

**JournalEntry:** A note, reflection, or update linked to a specific goal, milestone, or task.



# Entity Relationships and Constraints

Goal -> Milestones (1-to-Many): A goal is broken down into multiple milestones.

Milestone -> Tasks (1-to-Many): Milestones are achieved by completing assigned tasks.

Goal -> ProgressMetric (1-to-Many): Goals have metrics (e.g., "50% complete" or "100/50000 Words Written ").

Goal -> JournalEntry (1-to-Many): Tracks sentiment, and motivation over time.
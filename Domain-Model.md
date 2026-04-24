This domain model represents a goal-tracking system designed to break down high-level ambitions into actionable milestones, daily tasks, and measurable progress, accompanied by reflective journaling.


# Domain Entities

**User:** The individual creating the goals and tasks.

**Goal:** A high-level, time-bound objective.

**Milestone:** A significant accomplishment , or phase completion.

**Task:** Specific, actionable steps required to achieve milestones.

**ProgressMetric:** Quantitative or qualitative data tracking completion (e.g., wordsWritten, vocabularyLearned, lessonsCompleted, phaseCompleted, milesRan, runsCompleted).

**Reminder:** A note to remind the user to do something in regards to a specific goal

**Journal:** A note, reflection, or update linked to a specific goal.


<img width="1075" height="582" alt="Screenshot 2026-04-24 at 10 18 42 AM" src="https://github.com/user-attachments/assets/68411f97-ea41-474c-bce6-bb1639d86b30" />




# Entity Relationships and Constraints

Goal -> Milestones (1-to-Many): A goal is broken down into multiple milestones.

Milestone -> Tasks (1-to-Many): Milestones are achieved by completing assigned tasks.

Goal -> ProgressMetric (1-to-Many): Goals have metrics (e.g., "50% complete" or "100/50000 Words Written ").

User -> Journal Entry (1-to-Many): Tracks sentiment, and motivation over time.

User -> Set A Reminder (1-to-Many): Users create reminders that are specific to each goal.
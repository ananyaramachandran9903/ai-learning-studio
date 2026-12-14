# Pre-build UAT plan

**Execution status · Unexecuted.** All scenarios use proposed test fixtures for Daniel. Run against a build that supports the relevant behavior and record whether the output came from simulation or live AI. Compare the observed result with the expected result and capture the build, inputs, and evidence for any discrepancy.

| Test ID | Story and criteria | Type | Setup and steps | Expected result | Status |
| --- | --- | --- | --- | --- | --- |
| UAT-01 | US-AI-001 · AC-001A, AC-001B | Normal | Enter complete onboarding answers with both visual and hands-on preferences. Generate the profile. | Labeled fields reflect the answers. Both preferences are explained and the plain-language summary is at most 100 words. | Not run |
| UAT-02 | US-AI-001 · AC-001C | Edge | Complete onboarding except for weekly availability. Request a profile. | A question asks for availability. Existing answers remain and no time commitment is inferred. | Not run |
| UAT-03 | US-AI-002 · AC-002A, AC-002B | Normal | Use a complete SQL learning profile with prior foundational SQL experience and limited weekly availability. Generate the roadmap. | Ordered milestones show the required fields, fit the available time, and identify review or verification steps for relevant foundations. | Not run |
| UAT-04 | US-AI-002 · AC-002C | Edge | Set the goal to “I want to get better at technology” and request a roadmap. | A question asks for the intended domain or outcome. A specialized roadmap is withheld. | Not run |
| UAT-05 | US-AI-003 · AC-003A, AC-003B | Normal | Seed verified video and practice resources for one milestone. Open recommendations with a profile that prefers both. | Both formats appear. Each card includes the required fields and explains its relevance. | Not run |
| UAT-06 | US-AI-003 · AC-003C | Failure | Supply only unverifiable candidates for the milestone. Open recommendations. | The response explains the limitation, omits unverifiable titles and links, and asks about another format or broader topic. | Not run |
| UAT-07 | US-AI-004 · AC-004A, AC-004B | Normal | Load a roadmap with a completed milestone and an evaluation identifying a weak prerequisite. Lower weekly availability and request an update. | The proposal preserves completed records, revises the schedule, summarizes changes, and places practice before dependent work with a reason. | Not run |
| UAT-08 | US-AI-004 · AC-004C | Edge | With an existing roadmap, request “Make this easier” without specifying which part or constraint. | A targeted question asks what needs to change. The existing roadmap remains available without edits. | Not run |
| UAT-09 | US-AI-005 · AC-005A, AC-005B | Normal | Submit work that demonstrates one milestone objective and provides partial evidence for a second. Request feedback. | Feedback cites the supported skill, identifies the incomplete objective, and suggests evidence or practice to address the gap. | Not run |
| UAT-10 | US-AI-005 · AC-005C | Failure | Submit text unrelated to the milestone and request feedback. | The response asks for evidence tied to the objective and withholds a skill judgment. | Not run |

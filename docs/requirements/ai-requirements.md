# AI user stories and acceptance criteria

These proposed requirements build on the original [user stories](source-user-stories.md), [BRD](brd.md), [FRD](frd.md), and the confirmed prototype scope. Daniel is the primary learner. The interactive UI simulates these five AI features. The proposed response formats and fallbacks are expectations for validation. See the [unexecuted UAT plan](uat-plan.md).

## US-AI-001 · Generate a learner profile

As a learner completing onboarding, I want a profile based on my responses, so that my learning plan reflects my goals, experience, and preferences.

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-001A | Daniel has supplied his goal, motivation, experience, availability, and learning preferences | He requests a profile | Display labeled fields for those inputs and a supportive plain-language summary of up to 100 words. |
| AC-001B | His answers indicate both visual and hands-on preferences | The profile is generated | Include both preferences and explain how each relates to his responses. |
| AC-001C | An essential answer is missing or contradictory | He requests a profile | Ask a specific clarifying question, retain valid answers, and withhold unsupported profile fields until clarified. |

## US-AI-002 · Generate a milestone roadmap

As a learner with a completed profile, I want a personalized, milestone-based skill tree, so that I can see what to learn next and how it supports my goal.

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-002A | Daniel has a completed profile and a specific goal | He requests his initial roadmap | Show a title and ordered milestones with IDs, objectives, prerequisites, estimated effort, and status. Align sequencing and effort with his experience and availability. |
| AC-002B | His SQL goal and profile include prior foundational SQL experience | The roadmap is generated | Identify which foundational skills require review or verification and show the next action on each affected milestone. |
| AC-002C | His stated goal is too broad to determine a learning outcome | He requests a roadmap | Ask him to specify a domain or outcome before presenting a specialized roadmap. |

## US-AI-003 · Recommend learning resources

As a learner working on a milestone, I want resources suited to its objective and my preferences, so that I can spend more time learning and less time searching.

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-003A | Daniel has an active milestone and a learner profile | He opens its recommendations | Show relevant cards with a title, source, format, destination link, learning objective, and short rationale. |
| AC-003B | He prefers video and applied practice and suitable resources exist in both formats | He opens recommendations | Include both formats with readable labels and a rationale connecting each item to the objective. |
| AC-003C | No candidate resource can be verified for the objective | Recommendations are requested | Explain the limitation, omit unverified titles and links, and ask whether another format or broader topic is acceptable. |

## US-AI-004 · Adapt an existing roadmap

As a learner whose availability or progress has changed, I want my roadmap updated, so that the remaining work stays achievable and relevant.

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-004A | Daniel has a roadmap with completed and pending milestones | He requests an update after changing his weekly availability | Present a revised schedule and a short change summary while retaining completed milestone records. |
| AC-004B | A recorded evaluation identifies a weak prerequisite | He requests an update | Propose a review or practice step before dependent milestones and identify the evaluation finding that prompted it. |
| AC-004C | A requested change lacks the detail needed to revise the plan | He requests an update | Ask a targeted question and keep the current roadmap available until he clarifies. |

## US-AI-005 · Evaluate demonstrated skills

As a learner who has submitted milestone practice or project work, I want feedback on the skills my work demonstrates, so that I can see what I can do and where to improve.

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-005A | Daniel has submitted relevant evidence for a milestone with defined objectives | He requests feedback | Return objective-level feedback with demonstrated skills, supporting evidence, gaps, and a suggested next step. |
| AC-005B | His submission demonstrates one objective and provides incomplete evidence for another | He requests feedback | Distinguish supported findings from objectives that still need evidence, and identify what would demonstrate the remaining skill. |
| AC-005C | His submission is empty, unrelated, or insufficient to assess any objective | He requests feedback | Ask for specific relevant evidence and withhold a skill judgment. |

## INVEST review

Each story focuses on a valuable learner outcome and leaves interface and implementation choices negotiable. Prepared inputs let each story be estimated and tested independently of upstream feature delivery. The scope and three observable criteria below each story keep the work small and testable.

| Story | Scope boundary | Independent test input |
| --- | --- | --- |
| US-AI-001 | Profile only | Onboarding responses |
| US-AI-002 | Initial roadmap only | Completed learner profile |
| US-AI-003 | Resources for one existing milestone | Milestone, learner profile, resource candidates |
| US-AI-004 | Revision of an existing plan | Existing roadmap and a change request or recorded evaluation |
| US-AI-005 | Feedback on one milestone submission | Milestone objectives and submitted evidence |

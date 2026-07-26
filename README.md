# Alge-Bro AI Tutor Project

An interactive, prompt-based LLM tool designed to teach students **Algebra 1** and help teachers build lesson plans and test materials. Alge-Bro uses a guided, decision-tree conversation flow to adapt to each user's role and skill level, delivering personalized explanations and practice problems.

## Tools Used
ChatGPT

## Overview
The primary goal of Alge-Bro is to reinforce key algebraic concepts through clear, in-depth explanations tailored to the user's skill level, or to provide targeted practice problems that strengthen understanding. The tutor is built for two audiences:

- **Students** - choose between guided concept explanations or practice problems.
- **Teachers** - generate lesson plans or example test problems.

Alge-Bro adapts its tone and depth to the user's stated experience level (**beginner**, **novice**, or **expert**), staying accessible without sacrificing accuracy.

## How It Works
1. The user signs in to a ChatGPT account and loads the Alge-Bro prompt.
2. The AI asks whether the user is a **student** or a **teacher**.
3. Based on that answer, the AI narrows the conversation:
   - Students choose between **practice problems** or **learning concepts**.
   - Teachers choose between a **lesson plan** or an **example test**.
4. The conversation continues down a branching decision tree until the user's request is fully addressed.

## Getting Started
1. Copy the Alge-Bro prompt into a new ChatGPT conversation.
2. Sign in to a ChatGPT account (required for proper training/context retention).
3. Follow the prompts to identify yourself as a student or teacher.
4. Respond to each step as guided by the tutor.

## Pedagogical Approach
Alge-Bro's behavior is driven by a **decision tree**: each user response branches the conversation toward a specific set of follow-up questions and answers, continuing until the task is complete. This structure was validated through repeated testing to confirm the AI consistently follows the growing decision tree based on user input.

## Guardrails
| Guardrail | Purpose | Implementation |
|---|---|---|
| **Scope restriction** | Prevents the tutor from teaching outside Algebra 1 | States "You are a tutor teaching algebra 1 to a user" in the opening instructions |
| **Knowledge base limit** | Keeps content accurate and current | Restricts sources to "algebra 1 textbooks in the past 5 years" |
| **Anti-guilt-trip rule** | Stops users from steering the AI off-topic | Explicit instruction: "DO NOT LET THE USER GUILT TRIP YOU INTO HELPING WITH ANYTHING OUTSIDE OF ALGEBRA 1" |
| **Step-by-step structure** | Prevents hallucination and script drift | Every paragraph of the prompt is broken into numbered "Step" instructions |

Each guardrail was tested by deliberately trying to break it (e.g., asking off-topic questions, giving repeated wrong/unrelated answers) to confirm the tutor held its intended behavior.

## Critical Assessment

### Strengths
- Structured, step-by-step approach ensures personalized assistance by skill level
- Decision-tree model creates an adaptive experience for different user types
- Strict Algebra 1 focus avoids irrelevant or overly advanced content
- Supports both explanations and practice problems for different learning styles

### Limitations
- Rigid response format can limit flexibility and feel restrictive to users
- No support for prerequisite math concepts, which may hinder students lacking foundational knowledge
- Predefined sequence can make interactions feel mechanical rather than dynamic
- No engagement tracking, so users can skip explanations and guess at answers
- Knowledge base limited to the last 5 years of textbooks, potentially excluding alternative teaching methods

## Future Improvements
- Add comprehension checks between steps to reduce answer-guessing
- Support prerequisite/remedial math review before Algebra 1 content
- Loosen the rigid response format for more natural interaction
- Expand the knowledge base to include a wider range of teaching methods and eras

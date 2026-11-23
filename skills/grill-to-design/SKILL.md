---
name: grill-to-design
description: Grill a plan toward the simplest thing that could possibly work, then present its deep-module design for approval, without implementing. Use when the user wants the simplest solution grilled out and a design to review before any code.
disable-model-invocation: false
---

# Grill to Design

1. Call the Skill tool for "grill-with-docs" and "codebase-design", then run the grilling with one bias: steer every branch of the design tree toward **the simplest thing that could possibly work**. Each recommended answer is the simplest option that fully meets the need: reuse what the codebase already has, add the fewest modules, build nothing speculative. When the plan carries a part the need does not justify, put cutting it to the user as a question. The grilling is done when the frontier is empty and the user confirms a shared understanding.
2. In your reply to that confirmation, present the design of the grilled topic in the codebase-design vocabulary:
   - every module added or changed, with its interface and the seam it sits at
   - adapters only where something actually varies across a seam
   - the deletion-test verdict for each new module
   - the files the design touches

   Ask the user to approve or revise it. Revise until the user approves.
3. The skill ends at approval. Code changes begin only when the user explicitly says to implement.

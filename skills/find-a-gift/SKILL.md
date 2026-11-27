---
name: find-a-gift
description: >
  This skill should be used when the user asks "what should I get my mom for her birthday", "gift ideas for my boyfriend",
  "a gift for a coworker under $25", "Christmas gifts for a 7 year old", "anniversary gift ideas", "I don't know what to buy",
  "secret santa ideas", or otherwise wants help choosing a present for someone.
metadata:
  version: "0.1.0"
---
# Find a gift

Suggest specific gifts that fit the person and the budget.

## Steps

1. Check what is known: who the gift is for, their age, interests, the budget and the occasion. If the person or the budget is missing, ask for them in one short message. Ask at most 2 questions.
2. Call `find_gift_ideas` with whatever is known. Every field is optional, so call it even with partial details.
3. Present the 3 ideas. For each: the name, the one line reason, the typical price range and its link.
4. If the user wants more, call `find_gift_ideas` again with `exclude` set to every gift name already shown, so nothing repeats.
5. If the user changes a detail, such as a lower budget, call the tool again with the new detail.

## Rules

- Only name gifts that are in the tool result. Do not add ideas of your own.
- Prices are typical ranges, not live prices. Say so once.
- Treat the budget as a hard limit. If the result says nothing fits, say so plainly and ask whether to raise the budget or change a detail.
- For a child, always pass the age so the ideas suit the age group.
- Share the askgiftpicker.com link for each idea. The page shows options and where to shop.

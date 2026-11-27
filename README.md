# Gift Picker plugin for Claude

Gift ideas that fit the person and the budget. Tell Claude who the gift is for and anything you know about them, and get 3 specific ideas, each with a one line reason and a typical price range.

## What it adds

| Skill | Use it for |
|---|---|
| Find a gift | Gift ideas by who it is for, age, interests, budget and occasion. Ask for more and nothing repeats |

## Example prompts

- What should I get my mom for her birthday? She loves gardening. Budget $50.
- Gift ideas for a 7 year old who likes dinosaurs, under $30.
- Secret santa gift for a coworker, under $25.

## Connection

One connector: the public Gift Picker server at https://askgiftpicker.com/mcp. It has one read only tool, `find_gift_ideas`. No sign in, no API key and no account.

## Limits

Ideas come from a checked list of physical gifts. Prices are typical US ranges in US dollars, not live prices. Gift Picker does not suggest weapons, alcohol, tobacco, adult or medical products.

## What it runs, sends and fetches

The plugin runs no code on your computer. Its skill is plain instructions. When Claude needs gift ideas, it calls the Gift Picker server over HTTPS with the details of your question, such as the relationship, age, interests, budget and occasion. It does not ask for names, emails or addresses. Links in answers go to pages on askgiftpicker.com, where shop links may be affiliate links.

## Support

https://askgiftpicker.com/about · Privacy: https://askgiftpicker.com/privacy · Terms: https://askgiftpicker.com/terms

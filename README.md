# convert

**Claude writes code like a senior dev. It writes copy like a press release.**

A set of Claude Code skills that fix that — by making the agent *know before it writes*, and *critique before it ships*.

```bash
npx skills@latest add giorgosn/convert
```

---

You've felt it. You ask Claude for a landing page and get back "a powerful, all-in-one platform that helps you seamlessly unlock your potential." Every line sounds the same. None of it sounds like you. Nobody would buy from it.

So you do the thing. You write a giant prompt. "Be punchy. Don't sound like AI. Sound like a real founder." It's a little better. Next project, you write the giant prompt again. And again.

Here's the part nobody tells you: **the problem isn't the model. It's the order.**

## Bad copy starts typing too soon

Good copy is **80% knowing, 20% writing.** The knowing comes first — who is this for, what one thing keeps them up at night, what makes them not buy. A one-shot prompt skips all of that. It starts writing from a vague sense of your product, so you get vague copy. Mush in, mush out.

`convert` won't let Claude skip the knowing. It runs a loop:

```
   1. grill ───────▶ 2. write ───────▶ 3. critique
   copy-brief     landing-copy /       copy-critic
                  social-copy
                      ▲                     │
                      └──── fix & repeat ◀──┘
```

First it **grills you** — one sharp question at a time — until it actually knows the reader, the pain, the proof, and your voice. Then it **writes**, section by section. Then a **critic** attacks the draft against a checklist of everything that makes copy fall flat. It fixes what it finds.

That's the whole trick. Not a better prompt. A better process.

## Before and after

Same product. A tool that chases unpaid invoices for freelancers. Here's the one-shot prompt, then the same thing through `convert`.

**Before — one-shot Claude:**

> ### Streamline Your Invoicing Workflow
> InvoiceFlow is a powerful, all-in-one platform that helps freelancers seamlessly manage payments. With robust automation and an intuitive dashboard, you can effortlessly track invoices and optimize your cash flow. Sign up today and unlock your financial potential!

**After — `convert`:**

> ### You did the work three weeks ago. You still haven't been paid.
> Chasing a late client feels gross. So most freelancers just… wait. And quietly go broke.
>
> InvoiceFlow sends the awkward "hey, where's my money" follow-up for you — polite, on time, every time — until the cash hits your account. You never send another cringe text. You just get paid.
>
> **Get paid on time →**

Nobody had to write a giant prompt. The skills knew to lead with the pain, name the tribe, and ask for one thing.

## What's inside

| Skill | What it does |
|---|---|
| **`copy-brief`** | The grill. Asks you one sharp question at a time for the reader, the one painful problem, the single action, the objections, the proof, and your voice. Writes `copy-brief.md`. Nothing gets written until this is real. |
| **`copy-principles`** | The rulebook the rest is built on (reference). The frameworks, the sentence mechanics, a **swipe file** of proven copy, and a **smells** checklist of what kills a draft. |
| **`landing-copy`** | Writes a landing or sales page section by section — headline → problem → why it works → proof → objections → one ask. |
| **`social-copy`** | Writes posts, hooks, and threads that stop the scroll and hold it. |
| **`copy-critic`** *(agent)* | The ruthless reviewer. Attacks a draft against the smells checklist and hands back a scored, specific critique with fixes. |

## How to use it

1. **Grill first.** Say *"help me write copy for my product."* Claude runs `copy-brief` and interviews you. Answer straight — it pushes back on vague answers.
2. **Write.** Say *"write the landing page"* or *"write a launch thread."* It builds from the brief, showing you each piece.
3. **Critique.** The writer hands the draft to `copy-critic` (or ask for it). Apply the fixes. Repeat until it survives.

## "Do I really need this? I'll just prompt it myself."

You can. But your one prompt is one person's guess at the rules. This is the rules — pulled from the people who wrote the highest-converting copy ever:

- **The method** is distilled from [Sam Parr](https://www.youtube.com/watch?v=uf4fR3qcDkU) and the direct-response canon — Ogilvy, Sugarman, Hopkins, Halbert, Cialdini.
- **The discipline is the product.** It refuses to write before it knows. It critiques before it ships. A prompt can't force itself to do that — a loop can.
- **It's not hype-bait.** Every piece is built to a plain-English, 7th-grade floor. The `smells` checklist bans the exact "unlock your potential" voice you're trying to escape.

And it's not a prompt in a trenchcoat. It's five named, readable skills you can open and edit. Make it yours.

## Install

```bash
npx skills@latest add giorgosn/convert
```

Or drop it in as a Claude Code plugin — it ships a `.claude-plugin/plugin.json`.

Then open Claude Code and say: **"help me write copy for my product."**

## Credits

- Framework layout and the "grill" pattern: **[Matt Pocock](https://github.com/mattpocock/skills)**.
- Copywriting method: **[Sam Parr](https://www.youtube.com/watch?v=uf4fR3qcDkU)** and the direct-response masters he draws on.

MIT licensed.

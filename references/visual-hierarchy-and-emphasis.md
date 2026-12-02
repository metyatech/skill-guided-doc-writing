# Visual hierarchy and emphasis

Use this reference when detailed examples or a focused review checklist would
help improve a document.

## Reader checks

### Quick scan

Can the reader locate the main conclusion, key action or rule, and important
caveats from the title, headings, and emphasized text?

### Headings and emphasis skim

Reading headings and emphasized text should give a useful outline of the
document. It should not replace reading the supporting explanation.

## Structure checklist

- Start with the most important point rather than background history, unless
  the reader needs that context first.
- Keep each section focused on a reader question, topic, or decision.
- Break up dense passages when it makes the content easier to follow.
- Prefer bullets for lists, rules, steps, comparisons, and checks.
- Place exceptions near the rules they qualify.

## Emphasis checklist

- Emphasize information when it helps the reader identify its importance.
- Use bold for conclusions, key terms, rules, and calls to action.
- Use italics for nuance or soft caution.
- Use underline sparingly for likely mistakes or risky misunderstandings when
  the format supports it.
- Keep supporting sentences mostly plain.
- Do not target a fixed number of emphasized phrases or require emphasis in
  every section.

## When to pair a rule, example, and reason

Use the full combination when readers need to change behavior, may misapply a
rule, or are likely to ask why it matters.

Examples:

- A class rule: state the requirement, show an acceptable or unacceptable
  example when the boundary may be unclear, and explain the reason.
- A process guide: state the step and show correct execution when it is not
  self-explanatory; explain what the step prevents when useful.
- A policy page: state the requirement and explain its risk or responsibility
  when the reader needs that context.

Simple or familiar instructions do not need examples and explanations added
automatically. Add only what helps the reader apply the guidance correctly.

## Callout patterns

If the renderer supports callouts, use them when they separate distinct kinds
of information or help the reader find an important point.

- A takeaway or conclusion.
- An acceptable example.
- An unacceptable example.
- A reason or explanation.
- A final checkpoint.

Localized labels are appropriate when the document language is not English.
Do not add callouts for decoration or repeat a heading without adding a useful
distinction.

## Anti-patterns

- Dense passages that make the main point hard to find.
- Rules that are likely to be misapplied but have no clarifying example.
- Examples that omit an important reason when readers need to understand it.
- Emphasis applied so broadly that nothing stands out.
- Decorative callouts or repeated explanations.

## Rewrite pattern

### Weak

```md
Use generative AI appropriately. Check your work before you submit it. Be careful with sensitive information.
```

Why it is weak:

- No clear priority.
- No concrete action or check.
- No explanation of an important responsibility.
- No visible reading path.

### Stronger

```md
## Conclusion First

- **You may use generative AI.**
- However, **do not submit anything that you cannot explain yourself.**

### Check Before Submission

- **Can you explain what it does?**
- **Can you explain where to fix it if it breaks?**
- **Did you avoid entering sensitive information?**

:::tip[OK Example]

- Ask AI for possible causes of an error, then narrow the cause yourself and fix it.
  :::

:::caution[NG Example]

- Submit AI-generated code without checking what it does.
  :::

:::note[Why?]

- **A submission is work you are responsible for.**
- Even natural-looking AI output can include mistakes or unnecessary logic.
  :::
```

Why it is stronger:

- The takeaway and reader responsibility are easy to find.
- The reader has concrete checks to apply.
- The examples clarify acceptable and unacceptable behavior.
- Emphasis creates a reading path without setting quotas.

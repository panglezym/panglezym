<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/dark-mobile.svg">
  <source media="(max-width: 600px)" srcset="assets/light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/dark.svg">
  <img src="assets/light.svg" width="100%" alt="panglezym’s terminal with a pixel computer, Skill Arena and Agent Wrapped.">
</picture>

I build small tools that let you check what AI actually did. In one experiment, the same model reviewed six READMEs with and without the original Show Receipts skill. With the skill, off-topic comments fell from 28 to 8. The model caught one extra core issue. [See the original trial](https://panglezym.github.io/skill-arena/).

### Pick a challenge

**[Can you spot the skill?](https://panglezym.github.io/skill-arena/blind.html)** · Choose between two reviews of the same claim. Three rounds, original sources after each guess. [Play in Chinese](https://panglezym.github.io/skill-arena/blind.html?lang=zh) · [Skill Arena on GitHub](https://github.com/panglezym/skill-arena)

**[Your year with AI](https://panglezym.github.io/agent-wrapped/)** · Try a fictional year or open selected Codex and Claude Code logs locally. Export a pixel-art card with activity counts. [Agent Wrapped on GitHub](https://github.com/panglezym/agent-wrapped)

### Give your agent a job

**[Six practical skills](https://github.com/panglezym/skills)** · A button says “Saved.” Does the selection survive a reload? Try the [worked example](https://github.com/panglezym/skills/blob/main/examples/walkthrough.md) with `prove-it`.

```sh
npx skills add panglezym/skills --skill prove-it
```

**[Show Receipts](https://panglezym.github.io/show-receipts/)** · Catch a README that promises a missing file. [Get the review skill](https://github.com/panglezym/show-receipts#readme).

### Trace a number from source to decision

- [Ask My Data](https://panglezym.github.io/ask-my-data/) · Compare orders, payments and net sales on the same sample. [Original product design (Chinese)](https://panglezym.github.io/AI-Powered-Data-Query-Platform/).
- [Agent Office](https://panglezym.github.io/agent-office/) · Correct one refund and watch the team rerun only the affected steps.
- [Agent Autopsy](https://panglezym.github.io/agent-autopsy/) · Trace a missed refund through a failed workflow.
- [Decision Room](https://panglezym.github.io/decision-room/) · Score two forecasts against the outcome.

Follow me for more hands-on AI experiments, [suggest a blind test](https://github.com/panglezym/skill-arena/issues/new?template=challenge.md) or [visit my portfolio (Chinese)](https://panglezym.github.io/).

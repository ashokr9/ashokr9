# Adam Ahmed

I build tools that help people decide what to do when time, money or equipment is limited. My projects use Python, JavaScript and SQL, with a focus on planning, computer vision and operational data.

[Projects](#projects) · [AI coursework](#ai-coursework) · [Try Last Load](https://ashokr9.github.io/last-load/)

## Featured project · Last Load

**An exhibition closes in two hours. Which phone call could make room for another collection?**

I built [Last Load](https://github.com/ashokr9/last-load) for the [Create AI Agents Championship](https://www.dubaichambers.com/en/web/dubai-chamber-of-digital-economy/create-ai-agents), organised by the Dubai Chamber of Digital Economy. The planner tests changes to collection deadlines and finds another schedule when a recipient says no or a van drops out.

[![Last Load dispatch schedule showing six accepted collections across two vans](https://raw.githubusercontent.com/ashokr9/last-load/main/dispatch-preview.png)](https://ashokr9.github.io/last-load/)

In **480 synthetic cases**, the planner matched the maximum weight found by an independent search. It scheduled more weight than a heaviest-first rule in 182 cases and tied in 298. The test uses a fictional inventory. Real-world impact still needs a field trial.

[Run the simulation](https://ashokr9.github.io/last-load/) · [Read the planning code](https://github.com/ashokr9/last-load/blob/main/engine.js) · [Inspect the tests](https://github.com/ashokr9/last-load/blob/main/test.js)

## Projects

| Project | Question | Explore |
| --- | --- | --- |
| **Last Load** | Which collection deadline should a dispatcher renegotiate? | [Demo](https://ashokr9.github.io/last-load/) · [Code](https://github.com/ashokr9/last-load) |
| **MIZAN AI** | How do purchasing strategies compare when demand changes or a supplier falls behind? | [Demo](https://adam-ahmed-apps.tenderaccordion33.chatgpt.site/mizan.html) · [Research](https://github.com/ashokr9/MIZAN-Research) |
| **FieldLedger** | How do shift changes affect attendance and labour costs across five simulated sites? | [Demo](https://adam-ahmed-apps.tenderaccordion33.chatgpt.site/field.html) · [Project](https://github.com/ashokr9/FieldLedger) |
| **Study & Budget Tracker** | How do funding and spending compare by category? | [CS50P app](https://adam-ahmed-apps.tenderaccordion33.chatgpt.site/study.html) |
| **CS50 AI** | How do search algorithms, image classifiers and attention models behave on real examples? | [Project showcase](https://github.com/ashokr9/cs50-ai-showcase) |

## AI coursework

I completed all 12 assignments in Harvard’s **CS50 Introduction to Artificial Intelligence with Python**. Three examples from my [public showcase](https://github.com/ashokr9/cs50-ai-showcase) illustrate how I evaluate different methods.

- **Degrees** finds the shortest chain of shared film credits between two actors using graph search.
- **Traffic** classifies 43 types of road signs. A convolutional network reached **98.20% test accuracy** after 10 epochs on a stratified 60/40 split of 26,640 images.
- **Attention** visualises how individual BERT attention heads distribute weight across tokens in a sentence.

## Private work

**TBC AI** supports staffing, attendance review and payroll estimates. The implementation and operational records stay private.

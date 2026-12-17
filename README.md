# From AI Chatbots to AI Agents with MCP

**39 slides · 3 offline case studies · 1 local browser exercise**

Follow a tool call from the agent to the browser, then use three Android case studies to ask what a field name or line of code can actually tell us.

[**Download the complete seminar kit**](https://github.com/0xh1tesh/mcp-technical-seminar/releases/latest/download/MCP-Seminar-Kit.zip) · [Connect your agent](SETUP.md) · [Copy a prompt](PROMPTS.md)

## Present the seminar

| File | How to use it |
| --- | --- |
| [Interactive HTML](https://github.com/0xh1tesh/mcp-technical-seminar/releases/latest/download/MCP-Technical-Seminar.html) | Download and open locally in a browser. The slides work offline. |
| [PowerPoint](https://github.com/0xh1tesh/mcp-technical-seminar/releases/latest/download/MCP-Technical-Seminar.pptx) | Open in PowerPoint for the editable slide deck. |
| [Presenter notes](slides/Presenter-Notes.md) | Use the questions, explanations and transitions for all 39 slides. |
| [Sources and evidence](slides/Sources.md) | Check the counting rules, evidence excerpts, artwork credits and original archive fingerprints. |

In HTML use **← / →** to move, **F** for fullscreen, **O** for overview and **S** for presenter view. Slide 18 lets you choose an app. Press **V** to return and **E** where Evidence + appears. All content is visible on entry. Skip any older step-by-step reveal cues in the notes. Space advances the slide.

## Try an offline case study

Download one ZIP, extract it, open that folder in an agent with local file access and paste the contents of `PROMPT.txt`. You can also open `data.tsv` in a spreadsheet and check the counts by hand.

| Slides | Download | Question to check |
| --- | --- | --- |
| 19–24 | [Subway Surfers 3.73.0](https://github.com/0xh1tesh/mcp-technical-seminar/releases/latest/download/SubwaySurfers-3.73.0-lab.zip) | How do 160 requirements become 158 after two exclusions? Why count the 54 stats separately? |
| 25–30 | [WhatsApp 2.26.46.82](https://github.com/0xh1tesh/mcp-technical-seminar/releases/latest/download/WhatsApp-2.26.46.82-lab.zip) | Which of the 1,007 distinct event names describe metadata? What would demonstrate transmission? |
| 31–36 | [Instagram 458.0.0.58.163](https://github.com/0xh1tesh/mcp-technical-seminar/releases/latest/download/Instagram-458.0.0.58.163-lab.zip) | Which of the 735 registry keys describe gestures or device state? |

The public labs contain derived tables, selected seminar excerpts, a guide and a prompt. Original APKs and full decompiled files are excluded. Paths and hashes in the source notes refer to the original research files. Use [SHA256SUMS.txt](SHA256SUMS.txt) for this distribution. These counts describe specific builds and different categories. They cannot establish what happened on an individual phone.

## Run a live demo

1. [Configure Playwright or REA](SETUP.md) in a local MCP client. Mobile MCP is optional for extra phone exercises.
2. Try the **First browser action** in the [prompt library](PROMPTS.md), then **Browser challenge**.
3. For **Fill the practice form**, extract the kit and run the following from its root with Python 3 installed.

```sh
python -m http.server 8765 --bind 127.0.0.1 --directory practice
```

Open [the practice form](http://127.0.0.1:8765/) using fictional details. Stop the server with Ctrl+C. The [practice page](practice/index.html) runs locally.

Use only materials and devices you have permission to examine. Review each tool call before allowing changes. The project is an independent educational resource. App names and icons belong to their respective owners.

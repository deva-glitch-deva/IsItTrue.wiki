
# Is It True?

A fact-checker for the stuff that shows up in your feed. Paste a claim, drop in a Reel link, or upload a clip, and it tells you what the evidence says, with the sources right there so you can read them yourself.

I'm a B.Tech IT student and this is my project. It's a working prototype, not a finished product, and I'll be upfront about which parts are real and which are still demo (see [[Demo Mode and API Keys]]).

## Why I built it

I went to a protest once and saw what happened with my own eyes. Later I watched Reels about the same event and the story in them looked quite different from what I'd seen. That got me thinking: how would anyone watching those videos know which version to trust?

The obvious answer was "just ask an AI." But almost nobody does. To check one Reel you have to copy the link, work out what was actually claimed, open a chatbot, write a decent prompt, add context, and then judge the answer. It's a chore, so people skip it and believe the video.

So I didn't try to build a smarter AI. I tried to make checking take about as much effort as sharing. That's the whole idea.

## What you get back

Every check ends with one of four verdicts:

| Verdict | Meaning |
| --- | --- |
| **True** | Backed up by at least two independent sources |
| **False** | Contradicted by reliable evidence |
| **Misleading** | Partly true, but the context is missing or twisted |
| **Unverified** | Not enough evidence to call it either way |

Along with it you get a confidence score, a plain-language reason for that score, and the sources, each labelled (official, news, fact-checker). Every result also carries a line I refuse to hide: *AI-assisted estimate, not absolute truth.*

## Where to go next

- New here? [[Getting Started]]
- Curious how a check actually runs? [[How It Works]]
- Everything the app does: [[Features]]
- Why there are no API keys in my copy: [[Demo Mode and API Keys]]
- For the code-minded: [[Architecture]]
- What it will and won't do: [[Safety and Honesty]]
- Quick answers: [[FAQ]]
- What's next: [[Roadmap]]

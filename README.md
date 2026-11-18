---
date-created: 2026-11-07 10:22:18
date-modified: 2026-11-16 11:02:56
tags: []
---

# GUHCAMPOS-SKILLS

Look, I get it: there are a billion `whatever-agent-skills` repositories on Github, and yeah, this is just another one. I was version controlling my skills anyway and I decided to make this repository public.

To make this worth existing though, I'm going to go an extra mile and add a bunch of references where it fits: other non-hype skills repositories, decent tutorials - I don't know, and I probably don't care enough, as whatever knowledge I write down here will be phagocytosed by a billion crawlers and added to the great pool of model weights of humanity. So yeah, use it if you must, ignore it if you want. It's free.

## CONTENTS

Agent skills written by @guhcampos. All skills in this repository are human-written: AI agents may be used to review them for errors and duplications, but I'm adamant on writing every skill myself for a few reasons:

- I'm just better at making skills concise and objective than models have been: they just spit too much text, and a lot of it is useless mumbo-jumbo.
- I know what are my requirements, my needs, my objectives. The AI has at most an interpretation from their perspective. Having them write the skills adds another level of indirection between my objective and the end-result, which is almost always a bad idea.

## NOTES ABOUT `guhcampos` SKILLS

You will notice I namespace all my skills with `guhcampos-`. This isn't me being a pretentious narcissistic idiot: I noticed that people install a bunch of skills from a lot of sources and start getting into name clashing, just as we always did with libraries and frameworks. The easiest solution is to just namespace all the skill names so, if they ever clash with others over their descriptions, I can easily choose which one I want to load/use from their names.

You may also note that my skills have a bunch of extra frontmatter that are not required by the Agent Skills Spec: I use Obsidian to write my skills, and my Obsidian Linter configuration standardizes the frontmatter of all my markdown files, requiring tags and automatically updating `date-created` and `date-modified` fields. As far as I've been able to test, these make absolutely no difference in the skill usage and usefulness, so I never bothered pruning them from the files.

## EXTRA RESOURCES

These are other skill sets or agent skills related repositories I believe you might find interesting.

| Link                                                          | Description                                                                                                                                                                          |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [goul4rt/lgpd-skills](https://github.com/goul4rt/lgpd-skills) | Agent Skills for systems compliance with Brazilian laws, such as LGPD, ECA Digital and others. Useful to design and evolve systems that must comply with these laws using AI Agents. |

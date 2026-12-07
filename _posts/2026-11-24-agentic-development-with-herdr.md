---
layout: post
title: Agentic Development with Herdr
---
Most of my development work now involves running a few agents at once, each on
its own small task. The hard part isn't starting them, it's keeping track of
what each one is doing and reviewing their changes without losing context.
I've been using Herdr for this, along with a few personal mods:

- **Space Templates** start a space or agent with the right repositories and
  instructions.
- **Space Identities** give each space a colored badge, so I can tell them
  apart at a glance.
- **Copilot Tasks** shows an agent's running subagents from its pane header.
- **Markdown Draft** opens a draft in a preview tab, so I can review and edit it
  before an agent sends it anywhere.

## Start from a template

Each project gets its own space, and I start new work from a template. A
template knows which repositories and instructions an agent needs, so a new
session starts with the right context instead of me repeating it every time.

![Choosing a template in Herdr](/images/herdr-templates.png)

## Keep an eye on agents

The sidebar lists my spaces and every running agent, grouped by status. I can
hand off a task, move to something else, and come back when an agent is done
instead of watching a terminal.

## Review the changes

When an agent finishes, I open its space and check the work. The agent's
summary sits above a test watcher, with the diff in the Changes panel on the
right. If something looks off, I ask the agent for a follow-up right there.

![Reviewing an agent's changes in Herdr](/images/herdr-review.png)

That's most of the flow: start from a template, let a few agents work in
parallel, and review each change before it goes anywhere else.

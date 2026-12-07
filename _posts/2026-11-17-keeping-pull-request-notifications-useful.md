---
layout: post
title: Keeping Pull Request Notifications Useful
date: 2026-11-17 09:00:00 -0800
---
As agents take on more of our development work, it's easier to put together
changes and get feedback quickly. Our coworkers' time and attention are still
limited, though, so I think we need to be intentional about when we ask them
for a review.

When I request a code review, I want it to mean that the change is ready for
someone else's attention. If I'm still reviewing my own diff or fixing failing
tests, there's usually more I can do before asking a coworker to take a look.

Draft pull requests are useful for separating those two stages. I can push my
work, run CI, and get feedback from Copilot without putting the change in
someone else's review queue.

Here's the flow I use.

## Start with a Draft

The first thing I do is open a draft pull request. This gives me a place to
describe the change and see how it fits together, even if there's still work
left to do.

I leave review requests for later. The code is available if someone needs
context, but I'm not asking them to spend time reviewing it yet.

## Review the Diff

Before asking anyone else to review the code, I read through the diff myself.
I'm looking for things like leftover debugging code, unrelated changes, missing
tests, or an approach that's harder to follow than it needs to be.

Reading the change as a pull request is helpful here. It's a different view
from the files I've been editing, and it's the same view my coworkers will
have when they review it.

## Request Copilot Code Review

Once I've made those changes, I request a review from Copilot while the pull
request is still a draft.

I treat its comments as another pass over the code, not a checklist to accept
without thinking. Some suggestions are useful, and others don't fit the
context. I'd rather work through that feedback before bringing in a coworker.

## Address Comments and CI Failures

Next, I work through the outstanding comments and any CI failures. If I make
changes, I review the updated diff and make sure the checks pass on the latest
version.

The goal isn't to make the pull request perfect. It's to avoid asking someone
to point out problems I already have enough information to fix.

## Mark It Ready for Review

Once that's done, I mark the pull request ready for review and request the
appropriate reviewers.

Drafts don't eliminate every notification. Mentions and subscriptions can
still generate pings. What they give me is a way to make the handoff clearer:
this change is now ready for your attention.

I still want feedback on the design, the tradeoffs, and anything I've missed.
I'd just rather spend my coworkers' review time on those questions than on
cleanup I could have done first.

# Automation trigger audit

A cloned workflow looks finished long before it is. It has a name, a delay and a message, so it is easy to switch on and move along. The trigger is where I slow down.

## Why I do this

While directing an AI-assisted build of student nurture journeys, checking the existing triggers turned up two problems: some long list and shortlist conditions were swapped, and one shortlist workflow had no status filter. Either can put the right message in front of someone at the wrong moment.

## What I check

1. **Event.** Does it match what the person actually did?
2. **Status.** If one event covers several stages, is there a filter?
3. **Leftovers.** Are any IDs still pointing at the source campaign?
4. **Message.** Is the attached template the one for this stage and audience?
5. **Link.** Does it open the live site and not a demo?
6. **Overlap.** Could one action enrol someone in two journeys?
7. **Switch.** Has a person reviewed it before it goes on?

## Use it

Copy the list above, or give [SKILL.md](SKILL.md) to your AI assistant along with your workflow settings. The skill is a generic starting point and I have not tested this public version.

If you have a check I missed, open an issue. I would like to hear it.

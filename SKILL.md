---
name: automation-trigger-audit
description: Check marketing workflow triggers, filters, messages and links before anything is switched on.
---

# Automation trigger audit

Generic and untested. Adapt it to your own platform.

## Ask for
- The workflows to check, or an export of their settings
- The journey stages, in order
- The identifiers that should appear in each trigger
- The source campaign, if the workflows were cloned

## For each workflow, check
1. The trigger event matches the stage.
2. A status filter exists where one event covers several stages.
3. No identifiers from the source campaign remain.
4. The message matches the stage and audience.
5. Links open the live site.
6. No other workflow enrols on the same action.

## Rules
- Read only. Do not edit or switch on anything without approval.
- Say what you could not check.

## Report
A table with one row per workflow: trigger, message, issue found, suggested fix.

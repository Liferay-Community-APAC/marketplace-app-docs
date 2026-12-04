---
title: Known Issues
parent: Reference
nav_order: 4
---

# Known Issues

Known limitations in Liferay Legacy MCP 1.2.0.

## Drafts Are Only for New Articles

A change to a published article is published, or submitted for review, directly: Liferay's draft API ignores the ID of an existing article on these releases. Only new articles can be saved as drafts.

## An Article Waiting for Review Can't Be Changed

While an article has a version waiting for review, Liferay can't save it again. The article tools refuse first, and point to `list_review_tasks`.

## A Site's Workflow Can't Be Turned Off by the API

To turn off a site's review workflow for web content, use *Site Settings* → *Workflow*. No API on these releases removes it.

## The Administrator Tools Aren't Available Over HTTPS

`create_site`, `create_object`, the design tools, the administration API areas and JSON web services are available only to a person using the server on their own computer.

## Not Every AI Assistant Can Ask Yes or No in the Chat

From 1.5.0, the server asks for each change Yes or No in the AI assistant's own window when the assistant supports MCP elicitation. Over HTTPS, it also needs the MCP 2026-07-28 protocol: assistants on earlier protocol versions get an approval link instead, with approval links on ([Step 4](../installing/http.html#step-4-let-signed-in-people-make-changes-optional)), or the preview to confirm. AI Hub's MCP client can't ask, so AI Hub users keep approval links.

## A Restart Drops Sign-Ins

Sign-in sessions are kept in memory. After a restart, people sign in again.

## Related Information

- [Reporting a Bug](reporting-a-bug.html)
- [Compatibility](compatibility.html)

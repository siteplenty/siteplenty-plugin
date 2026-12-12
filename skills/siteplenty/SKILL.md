---
name: siteplenty
description: How to build and edit websites with the SitePlenty tools — finding the company and site, writing pages on a draft, previewing, checking for problems and publishing. Use whenever the user asks to build, change, check or publish a website in SitePlenty.
---

# Building websites with SitePlenty

SitePlenty turns the assistant into a website builder. The assistant writes the
pages; SitePlenty stores them, hosts them and sets every page up for Google and
AI search.

## Workflow

1. **Find the company.** Call `companies_findCompanies` first. Every other tool
   takes a `companyId`, and a user may have several companies.
2. **Find or create the site.** `site_builder_apiListWebsites` lists sites;
   `site_builder_apiListWebsitePages` lists a site's pages.
3. **Read the guide before the first change.** Call `skills_getSkill` with the
   skill each write tool names in its description. Follow it.
4. **Edit on a draft.** Read a file with `site_builder_apiReadWebsiteFile`, then
   write it with `site_builder_apiWriteWebsiteFile`. Changes go to a draft, never
   straight to the live site.
5. **Preview.** `site_builder_createWebsitePreviewSession` returns a link. Give it
   to the user and let them look before anything goes live.
6. **Check.** `site_builder_apiValidateWebsite` finds broken links and missing
   pieces. Fix what it reports.
7. **Publish only when the user says so.**

## Rules

- Never publish without the user's clear go-ahead.
- Don't invent facts about the user's business (prices, addresses, opening
  hours). Ask, or leave a clearly marked placeholder.
- Custom domains are connected in the SitePlenty app; until then a site lives at
  its app.siteplenty.com address.

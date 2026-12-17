---
layout: build
title: OmiFeed
description: A topic-first reading app that brings articles, videos, and public web content into one dashboard. Follow interests, browse a personalized For You feed, and open stories in a focused reader without losing your place.
tech: [Next.js, React, TypeScript, Prisma, SQLite, Railway]
year: 2026
status: Active
image: /assets/images/builds/omifeed/cover.svg
order: 7
---

## The idea

I wanted one place to keep up with the things I care about, without jumping between news sites,
video platforms, and bookmarks. OmiFeed organizes content around **topics** — AI, investing,
world news, photography, or any interest you choose.

<p><a href="https://omifeed.com" class="btn-outline" target="_blank" rel="noopener noreferrer">Open OmiFeed →</a></p>

## What it does

- **Topic feeds** with keywords, exclusions, source choices, and content-type filters
- **For You recommendations** informed by reading, saves, and explicit feedback, with controls to pause or reset learning
- An **in-app reader** for supported articles, alongside video playback and a swipe browsing mode
- **Saved stories, collections, notes, and reading progress** so you can return to something later
- **Grouped duplicate coverage** to reduce repeated stories from different outlets
- A **daily briefing** with a finite selection of reads, plus customizable themes and desktop column layouts

## How it's built

The app uses **Next.js, React, and TypeScript**, with **Prisma and SQLite** for accounts, topics,
saved stories, and reading activity. It runs on **Railway**. Public RSS feeds and web sources
supply the content; server-side extraction cleans supported article pages for the reader.

Content quality has been the hardest part: a headline is easy to collect, but useful context,
correct topic matching, and readable article text need more care. Publisher restrictions can
prevent full-text extraction, so the reader supports available excerpts and links to the original.

## Still evolving

I'm continuing to improve source reliability, recommendation quality, and mobile reading gestures.
OmiFeed focuses on public content discovery; availability varies by source. The source repository
is currently private.

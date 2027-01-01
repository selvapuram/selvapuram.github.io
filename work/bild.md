---
layout: study
order: 1
company: Axel Springer · BILD
brand: bild
logo: BILD
domain: Digital media
title: Keeping news articles consistent across mobile apps
permalink: /work/bild/
summary: At BILD, I replaced mutable state in the content transformation pipeline with immutable domain models. The goal was to make rendering problems easier to prevent and easier to trace.
next_company: HelloFresh
next_url: /work/hellofresh/
---

## How an article can change twice

A news article goes through several transformations before it reaches a phone. An early step might choose a lead image. A later one might build a list of media for the article body. If both steps edit the same object, changing the body can accidentally change the lead image too.

That example illustrates the class of problem I wanted to eliminate. When the result depends on the order of writes, the engineer investigating a rendering defect has to reconstruct every step that touched the article.

## Making each change visible

I moved the pipeline away from shared, mutable state. With immutable models, each transformation takes a value and returns a new one. The input stays available for comparison. A reviewer can see which fields the transformation intends to change.

For the image example, a focused test can build an article with a lead image, transform its body and assert two things. The output still has the expected image, and the original article is unchanged.

## What this buys us

The refactor helped reduce rendering defects. It also made it easier to reason about individual transformations. The trade-off is that constructing new values can increase allocation, particularly for long articles. I would measure that cost with representative payloads before optimizing it.

There is a separate boundary at the phone. A successful response tells me the server answered. To establish that the story reaches the reader intact, I also want to see a supported client decode the response and render the article.

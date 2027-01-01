---
layout: study
order: 2
company: HelloFresh
brand: fresh
logo: HF
domain: E-commerce
title: Connecting loyalty rewards to customer activity
permalink: /work/hellofresh/
summary: For a HelloFresh loyalty beta, I built a discount settings API and a scheduled pipeline that published customer attributes using Go, PostgreSQL and Kafka.
next_company: N26
next_url: /work/n26/
---

## Two different clocks

A discount setting changes when someone updates an offer. A customer’s attributes can change whenever they interact with the product. A loyalty program needs both kinds of information, but they move at different speeds.

I worked on the API for managing discount settings and the publishing path for customer attributes. A scheduled job triggered attribute events for the beta. That gave us a way to send updates on a predictable cadence.

## How fresh does an update need to be?

Imagine a customer reaches a milestone one minute after a scheduled run. With an hourly schedule, that customer could wait another 59 minutes before the next run even starts. That example is illustrative, and the acceptable delay depends on what the product promises.

For a reward shown at checkout, I would want eligibility checked in time for the purchase. For a summary sent the following morning, a scheduled update might be entirely sufficient. The distinction matters because a continuous stream of updates takes additional work to operate.

## What I would measure

The beta saw improved engagement. To understand why, I would follow the customer journey from the attribute update through to the offer being shown and redeemed. A published event proves only the first part of that journey.

I would track the age of the attributes when an offer is displayed alongside redemption rates. That makes it possible to spot a system that processes every event successfully while still showing customers yesterday’s rewards.

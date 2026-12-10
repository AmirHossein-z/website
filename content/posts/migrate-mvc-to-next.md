+++
draft = false
title = 'Incremental Migration from MVC to Next.js Using Rewrites'
date = '2026-12-10'
description = 'Lessons learned from proxying legacy backend routes through Next.js rewrites on a PaaS and fixing unexpected navigation slowdowns caused by Link prefetching.'
summary = 'How we handled an incremental migration from a monolithic MVC app to Next.js under a single domain using rewrites, and why switching from Next.js Link to standard anchor tags fixed a major navigation bottleneck.'
tags = ['nextjs', 'frontend', 'mvc', 'refactoring', 'web-architecture']
+++

In a project we recently worked on, we needed to gradually migrate parts of an existing MVC codebase to Next.js while temporarily keeping other pages on the legacy backend. To keep everything under a single domain without making users feel like they were being bounced between separate apps, we had two main options:

- Configuring routing at the web server level (e.g., Nginx)
- Proxying requests from Next.js to the backend

Since we were hosting on a PaaS and wanted to avoid managing server-level configurations, we decided to handle the routing directly inside Next.js.

## Finding the Right Proxy Approach

Our initial thought was to write a custom Route Handler for the backend routes—fetching the response from the backend and forwarding it back to the client. However, after some research, we realized Next.js already has a built-in feature designed for this exact scenario: **`rewrites`**.

As covered in the Next.js documentation, `rewrites` allow you to intercept incoming requests as they pass through the Next.js routing lifecycle (middleware, filesystem routes, etc.) and proxy them to a different destination before a `404` is triggered. With just a few lines of configuration, we had our incremental routing up and running.

## The Unexpected Bottleneck: `<Link>` Prefetching

After building and testing the app, we noticed severe lag whenever a user navigated from a standard Next.js page to one of the proxied backend pages.

At first, we assumed this delay was expected—after all, the browser had to load a full HTML document along with all its static assets from the backend. Still, the latency felt far too high to be normal.

Digging deeper, we found the real culprit: the default `prefetch` behavior of the Next.js `<Link>` component. Whenever a Next.js page rendered a link pointing to a backend route, Next.js would attempt to prefetch it and fetch an RSC payload, only to fail and fall back to a hard navigation to the destination page. That extra round-trip overhead was causing the sluggishness.

## The Fix

Fortunately, the solution was straightforward: replacing Next.js `<Link>` components with standard HTML `<a>` tags for any links pointing to proxied backend routes. Bypassing client-side prefetching eliminated the redundant requests and immediately gave us smooth, fast page transitions.

---

**Reference:** [Next.js Rewrites Documentation – Incremental Adoption of Next.js](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites#incremental-adoption-of-nextjs)

# Technical Case Study

## Context

We created VAULT, a mobile-first web app for sponsored photo and video challenges. Sponsors set up challenges with prizes, people enter with a photo or video, and others vote and comment. It also has sports picks, a showcase feed, direct messages, a wallet and notifications, with layouts for foldable phones.

## Goal

One mobile-first app for sponsors who fund challenges and people who enter them.

## Approach

A React and TypeScript front end over Supabase, with a shared set of components and layouts for foldable phones.

## Key decisions

- **Two sides to one challenge.** Sponsors set up challenges with prizes, entries are a photo or video, and others vote and comment.
- **Foldable layouts.** Layouts built for the dual-screen form factor.
- **Reporting a challenge.** A reporting flow for challenges.

## Technology

| Layer | Technology |
|---|---|
| Front end | React 19, TypeScript, TanStack Start and Query, Vite, Tailwind CSS, Radix, Motion |
| Backend | Supabase |

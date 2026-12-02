# The Shoe Shop

A learning project by two contributors. We build a small web product from the bottom up, so that we learn the tools by using them ourselves.

Where this document says **recommendations welcome**, it is asking for a second opinion: add, drop or change.

## Goals

1. **Learn tools we have not used before, or have barely used.**
2. **Write the code ourselves.** Agents help us; they do not build it for us.
3. **Design and build little by little.**

## 1. What we want to learn

- GitHub and GitHub Actions
- AWS, starting on the free tier, and how to keep its cost under control
- Cloudflare
- Terraform
- A frontend stack. React, Svelte, Vite and Next are candidates. **Recommendations welcome.**
- Working with two coding agents, Codex and Claude Code, from one shared set of rules
- Building and customising the setup those agents work in
- Designing non-prod systems from the ground up, learning about each component as we go
- Whatever else a piece of work turns out to need, for example a test runner such as Vitest
- Clean habits, such as git hooks that stop a secret from being committed

## 2. Writing the code ourselves

The best way to learn is to write the code. But finding the right documentation, and working out where to begin, can eat all the time.

So each piece of work starts with a short **design document**, owned by whoever is about to do the work and committed here. It says what is being built, the choices made, and how we will know it is done. Reading it tells the other contributor what is going on.

From the design, an agent writes a **track** for the person doing the work: where to learn it, and what to do step by step, but not how. A track is a personal study guide. It stays on that person's machine and is not committed.

Setup work is the exception: creating an account, or clicking through a console. It needs no design document, and its track spells out every step, because a wrong click there is hard to undo.

We are the implementors. Agents write the tracks, review our work and help us fix it. Either of us can ask an agent to take over at any point, but that is the exception.

Either of us can finish any piece of work alone.

## 3. Little by little

- There is no big picture of the app. We build from the bottom up.
- We think only about what the current piece of work needs.
- Something enters the repository only when one of us has decided it. That is our guard against scope creep.

An example: when the work is a landing page, we think about the landing page and nothing else. Whether a database ever comes into it is a question for another day.

## Decided so far

- Code, pull requests and CI live on GitHub.
- The repository is public and belongs to a free GitHub organization.
- Contributor privacy comes first. Everything here is written knowing that anyone can read it.
- The AWS account is opened when a piece of work first needs it, not before.
- The rules our agents follow are in [AGENTS.md](AGENTS.md).

## What we get out of it

Steady learning grows our engineering knowledge. As a bonus, it lets us aim at certifications along the way, such as AWS Developer Associate and HashiCorp Terraform Associate.

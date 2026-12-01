# Cyclical Code-Review & Bug-Fix Sub-Agent System

> Role: Agentic AI / Applied AI Engineer · Project 2
> Build order: 28 of 40 · Status: not started

## Goal
Build a LangGraph supervisor with specialized sub-agents (security auditor, test generator, diff reviewer) that inspects pull requests, runs tests in a sandbox, and iterates until checks pass.

## Stack
LangGraph, TypeScript or Python, GitHub API, Docker sandbox for test runs

## Build plan
1. Supervisor graph with routing to security, test-gen, and diff-review sub-agents
2. GitHub PR diff fetch and structured review comments output
3. Sandboxed test runner (Docker) returning pass/fail and logs
4. Fix-and-retry cycle with an iteration cap and a final summary

## Definition of done
On a seeded buggy repo, the system finds the planted bug and reaches green tests within the iteration cap.

## Working rules for Claude
- Never commit secrets. Keep keys in `.env` and commit `.env.example` only.
- Use synthetic or public data. Do not use real customer data or PHI.
- Keep a `README.md` in this folder updated with setup, run, and test commands once built.
- Add tests for the core logic and an evaluation or benchmark where the goal says measurable.
- Log decisions in a `DECISIONS.md` file when you choose between approaches.

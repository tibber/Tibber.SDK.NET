# 1. Record architecture decisions

Date: 2026-12-07

## Status

Accepted

## Context

Tibber.Sdk is the public .NET client for the Tibber API, used by developers outside Tibber. A change to its API
or its target frameworks breaks their code on upgrade, and the reasons behind such changes are lost when they live only
in pull request threads. Coding agents work in this repo too and need the same record.

## Decision

We record architecture decisions as Architecture Decision Records (ADRs) in `docs/decisions/`, in the format
[described by Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions). An ADR is
committed in the same pull request as the code that implements it.

## Consequences

Reviewers see the decision next to the change. Once merged, an ADR is append-only: a later change of direction gets a
new ADR that supersedes it.

# Definitions

* Risk - The likelihood that an issue will negatively impact the user experience.
* Visibility - The obviousness of an interaction to a nontechnical user.

## Priority

We categorize items by visibility and risk to establish priority.

1. Very High Priority - High risk, high visibility issues.
2. High Priority - High risk, low visibility issues.
3. Medium Priority - Low risk, high visibility issues.
4. Low Priority - Low risk, low visibility issues.

# Methods

## When to add a milestone

Based on our understanding of Priority, we can triage issues accordingly:

1. Very High Priority - Current or next milestone.
2. High Priority - Next available milestone.
3. Medium Priority - Next major milestone. (1.1.0 instead of 1.0.1 for example)
4. Low Priority - Next major milestone or contributor backlog.
5. Won't Fix - Contributor backlog.

## How to add/remove labels

DO
- Add `bug` to any bug (this will make it easy to find issues which should be fixed actually)
- Add `Info-needed` to issues which additional information should be provided
- Remove `Info-needed` from issues which additional information was provided
- Add `Duplicate` to duping issues
- Add `QA\no qa needed` to issues and PRs which do not require QA tests
- Add labels under `feature` to major features (eg. `feature/autofill`)
- Add labels under `misc` to minor or general features (eg. `misc/favicon`)
- Add labels under `OS` to issues which are specific to each platform (eg. `OS/Windows`)

DO NOT
- Remove the other labels, if any, from issues labelled with `Duplicate`
- Add labels under `OS` to multi-platform issues
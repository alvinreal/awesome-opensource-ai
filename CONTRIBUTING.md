# Contributing to Awesome Open Source AI

Thank you for helping improve this curated list.

Awesome Open Source AI is a curated list of open-source projects for people building with AI. The goal is to help readers find useful models, libraries, tools, infrastructure, datasets, and learning resources without sorting through a directory dump.

---

## Eligibility requirements

Software projects must meet all four requirements before approval:

1. **Open-source license.** An OSI-approved license must cover the code being submitted. Link to the license for that code.
2. **At least 30 days of public availability.** Link to a usable release, published package, or runnable commit that has been public for at least 30 days.
3. **Evidence of adoption.** The canonical repository has at least 25 GitHub stars, or there is at least one verifiable downstream use by someone outside the project. Link to the independent dependency, integration, or documented use if relying on that route.
4. **Currently usable.** The source repository is public and unarchived, with documented instructions to install or run the project.

Maintainers apply the same requirements to existing software entries in batches. Learning resources, datasets, and papers without an accompanying software submission follow the category guidance.

## Curation Philosophy

Good entries should have a clear reason to exist. They should help people build, study, run, evaluate, or understand AI systems.

Prefer projects with:

- Working code or usable artifacts
- Clear documentation or examples
- Active maintenance or obvious ongoing relevance
- Concrete usefulness for AI builders, researchers, operators, or learners
- A meaningful distinction from similar projects

Avoid projects with:

- Shallow demos or thin wrappers
- Abandoned repositories with no current value
- Hype-heavy descriptions
- Unclear licensing
- SEO-bait or keyword-only “AI” positioning
- General-purpose infrastructure that is only weakly related to AI
- Low-effort generated boilerplate

This list is curated, not exhaustive. Inclusion is based on maintainer judgment, practical usefulness, technical quality, and relevance to open-source AI.

---

## Current, Not Historical

The AI ecosystem changes quickly. Prefer current, useful representatives over keeping old entries by default.

When a newer version or better-maintained project clearly replaces an older one, update or replace the entry instead of accumulating stale alternatives.

Use this test:

> Would someone using this list today benefit from seeing both entries, or only the current best representative?

Keep multiple related entries only when they serve meaningfully different use cases.

---

## Submission Guidelines

Before submitting a project:

1. Check for duplicates in `README.md`.
2. Choose the most specific category and subsection.
3. Confirm the project is meaningfully related to AI.
4. Confirm the project meets the [eligibility requirements](#eligibility-requirements).
5. Write a factual one-sentence description.
6. Avoid marketing claims unless they are concrete and verifiable.
7. Run the validator locally:

```bash
python3 tools/validate_awesome.py --skip-remote
```

If you have a `GITHUB_TOKEN`, you can also run GitHub-backed validation:

```bash
GITHUB_TOKEN=... python3 tools/validate_awesome.py
```

---

## Entry Format

Use this format for GitHub projects:

```md
- [Project Name](https://github.com/owner/repo) - Factual one-sentence description. ![GitHub stars](https://img.shields.io/github/stars/owner/repo?style=social)
```

Use plain links for non-GitHub resources when a star badge does not apply.

Good description:

> High-performance vector search engine built in Rust with hybrid filtering and cloud-native deployment support.

Bad description:

> Revolutionary next-generation AI-powered vector database disrupting the industry with bleeding-edge performance.

---

## Pull Request Checklist

Use the [pull request template](.github/pull_request_template.md) and link to the evidence for each eligibility requirement. Explain what the project helps people do and how it differs from existing entries.

---

## Category Guidance

Use the existing categories in `README.md` as the source of truth. Add a new subsection only when the project does not fit any existing subsection and the new grouping would help future readers.

Each entry should be useful to someone browsing that category. Do not add projects only because they mention AI somewhere in the README.

---

## Maintainer Judgment

Maintainers may:

- Accept projects that meet the eligibility requirements and offer a distinct benefit to readers
- Reject popular projects that are off-topic, shallow, abandoned, or mostly hype
- Edit descriptions for accuracy and tone
- Move entries between sections
- Remove entries that become stale, misleading, or no longer useful

Maintainers consider eligible projects for fit and usefulness.

---

## Questions

Open an issue if you are unsure where a project belongs or whether it fits the list.

---

*Quality standard: maintained, documented, useful, and relevant to open-source AI.*

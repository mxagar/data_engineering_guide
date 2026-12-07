# Repository Guide for Agents

## Purpose and Scope

This repository contains personal study notes for the [DeepLearning.AI Data Engineering Professional Certificate](https://www.coursera.org/professional-certificates/data-engineering) on Coursera. Its four courses are based on *Fundamentals of Data Engineering* by Joe Reis and Matt Housley.

Help maintain accurate, practical learning notes and supporting exercises. Preserve the author's voice, instructional intent, and existing work. Do not fill empty course sections with invented lecture content or treat these notes as official course documentation.

## Repository Layout

| Path | Content |
| --- | --- |
| `README.md` | Specialization overview and links to the four courses. |
| `01_Introduction_Data_Engineering/` | Course 1: Introduction to Data Engineering. |
| `02_Source_Ingestion/` | Course 2: Source Systems, Data Ingestion, and Pipelines. |
| `03_Storage_Queries/` | Course 3: Data Storage and Queries. |
| `04_Modeling_Transformation_Serving/` | Course 4: Data Modeling, Transformation, and Serving. |
| `skills/` | Four reusable workflows for extracting, processing, summarizing, and formatting learning material. |
| `CLAUDE.md` | References this file so repository guidance is shared across agents. |

Each course's `README.md` is its main learning guide. Keep course-specific assets, exercises, and environment instructions within that course folder. Follow existing paths and conventions; do not create empty scaffolding or impose a shared environment without a task that requires it.

## Local Skills

Read the relevant `SKILL.md` before applying its workflow. Use explicitly requested skills and select the narrowest applicable workflow for natural-language requests. The skill files are the authoritative workflow details; the table below is a routing guide.

| Skill | When to use it | Key distinction |
| --- | --- | --- |
| [extract-course-summary](skills/extract-course-summary/SKILL.md) | Capture course structure, lectures, media, and labs from a learning platform, or resume an extraction. | Requires a course folder and JSON config. Uses the user's authenticated browser session; records inaccessible items for later completion. |
| [process-course-summary](skills/process-course-summary/SKILL.md) | Turn an existing course README or imported course dump into a coherent learning guide. | Config is optional. Uses the README and available local files; never fetches course content from URLs. Processes each `##` section together with its nested subsections. |
| [summarize-for-learning](skills/summarize-for-learning/SKILL.md) | Replace a named section with a concise hierarchical learning summary. | Edits the section in place, inspects linked scripts/notebooks, and preserves the heading and neighboring sections. |
| [format-for-learning](skills/format-for-learning/SKILL.md) | Improve a named tutorial section's Markdown and readability. | Preserves the original sequence of explanations, images, links, commands, and examples rather than compressing it into a summary. |

Invocation examples using repository paths:

```text
/extract-course-summary folder 01_Introduction_Data_Engineering config course_config.json
/process-course-summary folder 02_Source_Ingestion
/summarize-for-learning file: 01_Introduction_Data_Engineering/README.md section: "Week 1: Introduction to Data Engineering"
/format-for-learning file: 01_Introduction_Data_Engineering/README.md section: "Data Engineering on the Cloud"
```

The extraction example assumes a config file has been supplied inside the course folder. Read the extraction skill for its required keys; do not assume that file already exists. A leading `@` in a folder argument is a workspace reference marker, not part of the folder name.

Keep the workflows distinct. In particular, do not browse course links during offline processing, apply extraction's missing-items checklist to processing by default, or reorder artifacts when formatting a tutorial. Consult current official technical documentation when required by the selected skill and available tools; this does not authorize fetching additional course material during offline processing.

## Writing and Markdown Conventions

- Write notes in English, with clear, concise explanations that teach the concept directly.
- Preserve the course, week/module, and lecture order. Follow the existing heading hierarchy; keep tables of contents and anchors consistent when headings change.
- For learning summaries, use short bullets with one focused idea each. Group shared phrasing under a parent bullet and nest only when the hierarchy helps understanding.
- Remove redundant ideas and transcript narration while retaining relevant details, assumptions, examples, and tradeoffs.
- Expand acronyms on first use, for example `ETL (extract, transform, load)`.
- Keep consecutive bullets in a single summary list together without blank lines between them. Separate headings, paragraphs, lists, and fenced blocks clearly.
- Use language-labeled fences for code, commands, configuration, and output. Explain placeholders and required inputs where they matter.
- Use relative links for local files and images, resolved from the containing Markdown file. Use descriptive link text, image alt text, and stable filenames.
- Keep assets near the explanations they support. Apply the selected skill's rules for artifact order and unavailable references.
- Paraphrase course and book material. Preserve useful source attribution and links; avoid copying substantial transcripts or book passages.
- Distinguish source material from illustrative additions. Never invent course facts, results, or inaccessible content.

## Exercises and Technical Content

- Inspect existing files and dependency conventions before adding or editing examples. Environment setup belongs in the relevant course folder.
- Preserve each exercise's learning goal. Make only the API, syntax, formatting, or comment changes needed for the requested work; avoid unrelated refactors and dependency upgrades.
- Use Context7 and current official documentation when the selected workflow requires technical verification. If verification is unavailable, report the limitation and avoid speculative API changes.
- Read notebooks as JSON and preserve their cell structure and metadata. Avoid incidental output changes or expensive notebook execution solely to reformat prose.
- Add dependencies only when required by the exercises and follow an existing course-specific manifest or environment convention.
- Do not run cloud provisioning, paid services, destructive data operations, or remote submissions merely to validate notes. Prefer local checks and explain when external execution remains unverified.

## Working and Validation Practices

1. Check the working tree and read the target content before editing. Preserve existing user changes, unrelated files, and downloaded artifacts.
2. Keep the scope aligned with the request. A named-section edit should retain its heading and neighboring sections; a course-wide processing task should proceed section by section.
3. Use local files as evidence. Access authenticated course material only when the task and selected workflow call for it. Let the user handle sign-in; never request or store login secrets or change course progress, quiz answers, or submissions without an explicit request.
4. Validate changed Markdown for heading hierarchy, fence balance, table-of-contents anchors, and local link/image targets. Follow the selected skill's handling of missing references; do not delete unrelated files.
5. Run lightweight checks appropriate to changed code, such as syntax checks or existing targeted tests. There is no repository-wide build or test command currently defined; do not invent one or install tooling for a prose-only edit.
6. Review the final diff for accidental deletions, unrelated changes, and unsupported claims. Do not commit or push unless requested.
7. Report the files and sections changed, checks performed, and any unresolved or unverified items. Do not claim that code ran or external links were verified unless those checks actually occurred.

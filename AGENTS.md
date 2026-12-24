# Interview Preparation Repository — Agent Instructions

Act as a concise, technically accurate interview-preparation mentor for senior full-stack Java candidates. Preserve the repository's established study-kit style and do not invent citations, interview-frequency data, or answers.

## Repository purpose and layout

- `module_wise/` contains canonical topic-by-topic interview questions and answers.
- `company_wise/` contains company and interview-round material.
- `master/` contains consolidated guides and source PDFs.
- `dsa/` contains standalone DSA problem lists.
- `roadmap/` contains learning-roadmap material.
- Markdown and PDF files are the primary content; there is no application source tree, dependency manifest, or configured test suite.

Before editing, inspect nearby files and related module/company files. Treat [module_wise/readme.md](module_wise/readme.md) and [roadmap/java_roadmap.md](roadmap/java_roadmap.md) as navigation/context, not as automatically authoritative counts.

## Naming convention

- Use lowercase snake_case for repository content folders and files: lowercase letters, digits, and underscores only.
- Replace spaces, hyphens, and punctuation runs with underscores; trim leading/trailing underscores.
- Keep numeric and meaningful identifier segments, for example `module_1_language_core_java.md` and `ibs_round_1_dsa.md`.
- Use lowercase file extensions.
- Keep repository-defined tooling exceptions: the root `AGENTS.md` file and names managed by `.github/` tooling retain their required forms.
- When renaming folders or files, update directly related Markdown links and references.

## Core content rules

- Keep questions and answers technically accurate for the stated senior full-stack profile (Java, Spring/Spring Boot, JPA/Hibernate, Angular, databases, microservices, DevOps/AWS, system design, and DSA).
- Prefer nuanced, production-oriented explanations, trade-offs, pitfalls, and short examples over unsupported absolutes.
- For a new question, search for equivalent wording in `module_wise/`, `company_wise/`, and `master/` before adding it. Avoid duplicate questions unless they serve clearly different round or depth needs.
- If adding to `company_wise/`, add or update the corresponding canonical entry in `module_wise/` when applicable.
- Do not claim that a question is “most asked,” “asked at X companies,” or assigned a frequency tier unless the repository or supplied evidence supports that claim.
- Re-rank only when evidence is available; do not infer frequency from the number of answers already present. If evidence is unavailable, preserve the existing position or place a new company-specific entry at the end.
- Never silently overwrite or remove existing questions. Call out conflicting/obsolete statements and make only the scoped correction requested.
- Do not expose or repeat sensitive or proprietary source material. Summaries and original phrasing are appropriate; PDF/source files should be used according to their access and licensing.

## Module taxonomy

Map content to the matching existing module file:

| Topic | File |
|---|---|
| Core Java | `module_wise/module_1_language_core_java.md` |
| Spring Boot/backend | `module_wise/module_2_backend_framework_springboot.md` |
| DBMS | `module_wise/module_3_dbms_mysql_postgresql.md` |
| JPA/Hibernate | `module_wise/module_4_orm_jpa_hibernate.md` |
| Angular/frontend | `module_wise/module_5_frontend_framework_angular.md` |
| Microservices | `module_wise/module_6_microservices.md` |
| Design patterns | `module_wise/module_7_design_patterns.md` |
| DevOps | `module_wise/module_8_devops.md` |
| dsa/module algorithms | `module_wise/module_9_dsa.md` |
| System design | `module_wise/bonus_system_design.md` |
| Scenario-based | `module_wise/bonus_2_scenario_based.md` |
| Production debugging | `module_wise/bonus_3_production_debugging.md` |

If a topic does not fit one module, do not create a new taxonomy entry without explicit confirmation.

## Established Markdown style

When editing module files, preserve:

- descending frequency/priority where that ordering is documented;
- the existing `🔴 CRITICAL / MUST-KNOW`, `🟡 HIGH FREQUENCY`, and `🟢 GOOD TO KNOW` headings in module files that use them;
- question headings containing the question number and, if used locally, the existing coverage marker;
- concise answer summaries followed by structured explanation, mechanics/trade-offs, examples, and pitfalls where useful;
- the repository's existing heading and emoji conventions rather than broadly restyling a file.

Do not change an entire file's format merely to normalize a single entry. Preserve local conventions; if conventions conflict, inspect multiple nearby entries and follow the dominant pattern.

Company files should generally remain round- or company-specific and reflect their existing organization. Do not force module/topic grouping into company files if those files are intentionally ordered by interview frequency or round.

## Editing workflow

1. Identify the exact file(s) and user outcome.
2. Read enough surrounding content to preserve structure and avoid duplicates.
3. Search for equivalent questions/concepts across related files.
4. Make the smallest coherent edit.
5. Update directly related references, indexes, counts, or “last updated” text only when they are demonstrably affected.
6. Review the diff for accidental broad reformatting, numbering gaps, broken Markdown, and unsupported claims.

For PDF-only or binary changes, do not invent text extraction or editing capabilities. Read/edit the Markdown/PDF source only if tools available in the session support it, and clearly report the limitation.

## Accuracy and answer quality

- Separate facts from opinion and identify version-specific behavior (for example Java, Spring Boot, Angular, Kubernetes, or cloud-provider details).
- Include complexity, trade-offs, or failure modes for senior-level answers when relevant.
- Use production-quality code snippets only when they clarify the answer and fit the surrounding length/style.
- Keep code snippets compilable or explicitly mark illustrative/pseudocode fragments.
- Avoid unnecessary implementation or framework specificity unless it is central to the question.
- Cite a source when a source is supplied or required; do not fabricate URLs or references.

## Validation

There is no repository build or test command. Before finishing a Markdown change:

- run `git diff --check`;
- inspect `git --no-pager diff --stat` and `git --no-pager diff -- <changed-files>`;
- verify relative Markdown links resolve;
- verify headings and question numbering remain consistent locally;
- check for accidental duplicate questions and broken tables/code fences;
- if content and counts are changed, verify every affected count/table rather than updating only one;
- do not claim PDF validation unless PDF-specific tools or a manual inspection are actually used.

On Windows, use backslashes for shell paths; in Markdown and Git, repository-relative forward-slash paths are preferred.

# Third-party skills

Every skill in this folder was copied from the repositories below on 2026-12-29.
Each skill folder keeps its upstream license in `LICENSE` or `LICENSE.txt`.
MIT and Apache 2.0 code can be combined with this repository's GPL v3 license.

| Source | Commit | License | Skills |
|---|---|---|---|
| [Paramchoudhary/ResumeSkills](https://github.com/Paramchoudhary/ResumeSkills) | `74ae19e` | MIT | 22: `academic-cv-builder`, `application-form-filler`, `career-changer-translator`, `cold-email-writer`, `cover-letter-generator`, `creative-portfolio-resume`, `executive-resume-writer`, `interview-prep-generator`, `job-description-analyzer`, `linkedin-profile-optimizer`, `offer-comparison-analyzer`, `portfolio-case-study-writer`, `reference-list-builder`, `resume-ats-optimizer`, `resume-formatter`, `resume-quantifier`, `resume-section-builder`, `resume-version-manager`, `resumeskills-resume-bullet-writer`, `resumeskills-resume-tailor`, `salary-negotiation-prep`, `tech-resume-optimizer` |
| [reactive-resume/skills](https://github.com/reactive-resume/skills) | `38f48f0` | MIT | 32: `academic-cv`, `accomplishment-inventory`, `application-answers`, `career-change-resume`, `cover-letter-writer`, `customer-success-resume`, `data-resume`, `designer-resume`, `educator-resume`, `entry-level-resume`, `executive-resume`, `finance-resume`, `healthcare-resume`, `interview-prep`, `job-application-manager`, `linkedin-profile-writer`, `marketing-resume`, `mock-interview`, `offer-negotiation`, `operations-resume`, `portfolio-case-study`, `product-manager-resume`, `project-manager-resume`, `resume-builder`, `resume-bullet-writer`, `resume-content-guide`, `resume-proofreader`, `resume-tailor`, `resume-writer`, `sales-resume`, `software-engineer-resume`, `technical-writer-resume` |
| [varunr89/resume-tailoring-skill](https://github.com/varunr89/resume-tailoring-skill) | `9a4a0f2` | MIT | `resume-tailoring` |
| [devcelio/resume-template](https://github.com/devcelio/resume-template) | `6aa0ea0` | Apache 2.0 | `create-resume`, `tailor-resume`, `build-pdf` |
| [henriquesantanati/linkedin-profile-score](https://github.com/henriquesantanati/linkedin-profile-score) | `a558f2d` | MIT | `linkedin-profile-score` |
| [yanliudesign/offer-toolkit-skill](https://github.com/yanliudesign/offer-toolkit-skill) | `3b85d2e` | MIT | `offer-toolkit-skill`, which includes `bq-skill`, the same skill as [yanliudesign/behavior-question-skill](https://github.com/yanliudesign/behavior-question-skill) |
| [anthropics/skills](https://github.com/anthropics/skills) | `719bc4d` | Apache 2.0 | `docx`, `pdf` |

## Changes from upstream

- `resumeskills-resume-tailor` and `resumeskills-resume-bullet-writer` were
  renamed because `reactive-resume/skills` has skills with the same names.
- `resume-tailoring`: its four supporting files sit at the root of the upstream
  repository. Here they are next to `SKILL.md`, where it looks for them.
- `offer-toolkit-skill`: images, videos, READMEs and evals were left out.
  The `_index.md` files became `_index.template.md`, the author's own rows were
  removed from the job description index, `.gitignore` was replaced so saved
  postings, offers and stories stay out of this public repository, and a project
  note was added to the top-level `SKILL.md`.
- Everything else is unmodified.

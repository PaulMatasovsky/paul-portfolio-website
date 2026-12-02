# QA Audits

**Project status:** **In Progress** · **Activity:** Active  
**Approach:** Human-led testing, using my AI-led [QA Toolkit](https://github.com/PaulMatasovsky/qa-toolkit)

This is where I keep the results of hands-on QA testing on my own projects. The QA Toolkit holds the blank templates and checklists. This folder holds what actually happened when I used them.

## Audits

| Audit | What was tested | Status | Results |
|---|---|---|---|
| Website 2.5 smoke and regression test (December 1, 2026) | [paulmatasovsky.com](https://paulmatasovsky.com/) after the Website 2.5 redesign | **In Progress** | [Smoke test](Portfolio_Site/Smoke_Test.md): 15 pass, 1 fail. [Regression test](Portfolio_Site/Regression_Test.md): 26 pass, 2 fail, 5 N/A. Two bugs, [BUG-001](Portfolio_Site/Bugs/BUG-001.md) and [BUG-002](Portfolio_Site/Bugs/BUG-002.md), are fixed and retested. I logged them together in ServiceNow as one practice incident (INC0010002) and marked it resolved. |

## How Each Audit Is Organized

Each audit gets its own dated folder, following the [toolkit conventions](https://github.com/PaulMatasovsky/qa-toolkit#conventions):

```text
2026-11-website-2.5-regression/
├── Test-Plan.md
├── Website-Regression-Test.md
├── Test-Execution-Log.md
├── Test-Summary-Report.md
├── bugs/
│   └── BUG-001.md
└── evidence/
    └── BUG-001-short-description.png
```

A check is only marked **Pass** after I've run it. Screenshots are cropped or blurred to remove private details before they're committed.

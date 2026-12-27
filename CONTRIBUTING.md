# Contributing to Forms.md

## Working in this fork

This is a working copy of [Forms.md](https://github.com/formsmd/formsmd). Check the upstream issue list, active pull requests and contribution rules before proposing a change there. A local branch can contain work that has not shipped upstream. Name the exact branch or commit you tested.

### Choose one problem

Start with the task that failed or the instruction that confused you. Combine related symptoms in one report. Explain who would benefit from a proposal and what a successful result would look like. Discuss large interface or format changes before building them.

### Show what happened

Give the environment, version, shortest reproduction, expected and observed results, and frequency when known. Incomplete reports are welcome. Distinguish a source observation from a run, and describe gaps instead of guessing. For a documentation problem, point to the first unworkable step.

For a form issue, include the smallest Composer template and the answer sequence that exposes it. For example, switch between **Other** and **Founder** in the [onboarding form](README.md#usage) and note whether an invisible required field still blocks navigation.

For source changes, install the locked dependencies with `npm ci` and run `npm test`. Try the affected interaction by keyboard and pointer. Run `npm run build` when changing distributions and review any formatting or generated changes it creates.

### Share evidence safely

Use mock responses and a local endpoint. Remove request headers, real uploads and stored tokens. Capture the relevant task with a clean example. Add meaningful alt text and a caption that explains the result. If a screenshot cannot show the behavior, add a small test or text output. Report sensitive flaws through the upstream project's private security channel.

### Request review

Keep the diff focused and link any related work. Report exact checks, observed results and untested cases. Where practical, include a regression that fails on the old version. For documentation, verify links, examples and the rendered page. The human author reviews all changes, including AI-assisted work, and takes responsibility for the result before marking a draft ready. Follow the target repository's own terms and review process.

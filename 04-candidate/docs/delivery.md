# Candidate delivery

## Staged files and their roles in adoption

Candidate stages exactly five consumer files in [`04-candidate/deliverables/`](../deliverables/). Engineering documentation stays outside this directory. Once the product is stable, valid and complete, the requester intends to distribute all five files from a separate repository. Distribution remains unimplemented. [`docs/architecture.md` § Candidate stage and consumer package](../../docs/architecture.md#candidate-stage-and-consumer-package)

| Staged source | Use in adoption (paths relative to the project root) |
| --- | --- |
| [`04-candidate/deliverables/pre_AGENTS.md`](../deliverables/pre_AGENTS.md) | Install the operating contract as root `AGENTS.md`. No other instruction file is needed from the package when no bridge applies. |
| [`04-candidate/deliverables/pre_CLAUDE.md`](../deliverables/pre_CLAUDE.md) | For Claude Code, add root `CLAUDE.md`. |
| [`04-candidate/deliverables/pre_copilot-instructions.md`](../deliverables/pre_copilot-instructions.md) | For GitHub Copilot, add `.github/copilot-instructions.md`. |
| [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) | Consult the adoption guide for setup, precautions and first use. |
| [`04-candidate/deliverables/pre_README-powerusers.md`](../deliverables/pre_README-powerusers.md) | Consult the practical guide for examples, compatibility and adoption checks. |

Adopters can use the guides without installing them or replacing their project's `README.md`. This mapping prescribes no location for optional local copies.

Check the replacement precautions for the contract and each applicable bridge. Before overwriting instructions, the person responsible for adoption must review and confirm which practices, conventions and workflows to retain or replace. Verify any project facts found only in the old files and preserve them in appropriate project documentation before replacement. Retained rules belong in authoritative instruction files as compatible additions or part of an explicitly authorized adaptation. [`04-candidate/deliverables/pre_README.md` § Get started](../deliverables/pre_README.md#get-started)

## Verify delivery by context

Choose checks for the change and the claims at issue. Identify the files, versions and layouts involved. What should a reader find or a tool load? Resolve each affected reference from its intended location and check the displayed path against the reader's task. Inspect the content even when the file and heading exist. A link meant to explain adoption could reach a project's own *Get started* section about building the project. [`docs/conventions.md` § Verifying documentation](../../docs/conventions.md#verifying-documentation)

For a failure, record the layout, referring file, literal target, intended destination and what happened. Distinguish a missing file or heading, a path outside the package and a reference that reaches the wrong content.

### Engineering staging

Compare the directory and its contents with the [five files and their roles](#staged-files-and-their-roles-in-adoption). Follow links from each staged guide. For example, the link labelled `.github/copilot-instructions.md` should open the staged Copilot bridge. Its label tells readers where to install it. The bridges' own targets resolve from their installed locations. They need not resolve from staging.

Check that the Copilot header matches the contract's release date and upstream URL. Different versions can share both values. Claude's import needs no corresponding header.

The URL identifies the source for attribution, provenance and publicity. It supplies no operating knowledge. Check that readers can adopt and use the package without following it. Even optional navigation into engineering documentation is excluded. [DEC-044 — Distribution, adoption and repository attribution](../../docs/decisions/DEC-044-distribution-adoption-and-repository-attribution.md#dec-044--distribution-adoption-and-repository-attribution)

For [PR1](../../02.0-formulation/deliverables/baseline.md#established-product-requirement), read the delivered contract on its own. Under the current [R5](../../02.0-formulation/deliverables/baseline.md#r5) explanation, check that every generic operating duty is recoverable without a guide, bridge policy or the engineering tree. This inspection alone cannot establish loading or behavior.

### Adopting project

Check that adoption works with the project's own README in place and both guides outside the project. Compare the [installed files and paths](#staged-files-and-their-roles-in-adoption) with the intended contract and applicable bridges, accounting for any authorized local adaptations. Verify the [bridge targets and loading](#diagnose-a-delivery-or-loading-issue) in that environment.

### Future distribution

The repository, layout, filenames, any transformations and publication arrangements remain undecided. The plan authorizes neither adaptation nor release.

Once an arrangement exists, compare what consumers obtain with all five staged sources. Can readers navigate between the guides, find the instructions to copy and identify where to install them? Verify the license destination separately. Even byte-for-byte copies can lose working links when files move.

For an authorized transformation, verify affected instructions, references and provenance in the resulting package. Determine what earlier evidence still supports and where fresh evidence is needed. For instance, a wording edit can leave a bridge path intact. Observations of agent behavior with the staged wording alone cannot establish equivalent behavior after an instruction changes. [`04-candidate/docs/maintaining-candidate.md` § Verify and judge the evidence](maintaining-candidate.md#verify-and-judge-the-evidence)

## Diagnose a delivery or loading issue

**Which files are present?** Compare the installed files with their sources. Trace differences back to staging, accounting for any intervening adaptations. Resolve each applicable bridge target and compare the bridge's contents with the selected integration. Record discrepancies between Candidate and Design and track their remediation. [`03.0-design/deliverables/delivery-and-portability.md` § Why the bridges differ](../../03.0-design/deliverables/delivery-and-portability.md#why-the-bridges-differ)

- From root `CLAUDE.md`, Claude Code's native `@AGENTS.md` import targets the local root contract.
- From `.github/copilot-instructions.md`, Copilot's `../AGENTS.md` link identifies that same contract. The bridge explicitly directs reading and following it within the tool's hierarchy and permissions. The link alone does not establish automatic inclusion.

Neither bridge adds operating policy or a common response to loading failure. An unloaded contract cannot govern that failure. Actual tool and requester instructions apply.

When revising a bridge, check the [staged content and provenance](#engineering-staging) as well as the [installed target](#adopting-project). If the change affects setup or diagnostics, check the corresponding explanation in both guides. [`04-candidate/docs/consumer-guides.md` § Meaning and evidence checks](consumer-guides.md#meaning-and-evidence-checks)

**Which instructions reached the agent?** Compare dated provider guidance with the interface, settings and diagnostics in use. A bridge can appear in a list of discovered files while inclusion of the contract remains unconfirmed. Check which instructions actually loaded. For partial loading, investigate the effective limit and what shares it. If considering shorter wording, check the available headroom and the scope of the accepted trade-offs. [`03.0-design/deliverables/delivery-and-portability.md` § Installed paths and provider discovery](../../03.0-design/deliverables/delivery-and-portability.md#installed-paths-and-provider-discovery) · [`04-candidate/docs/maintaining-candidate.md` § Keep the contract self-contained and portable](maintaining-candidate.md#keep-the-contract-self-contained-and-portable)

**What governed the action?** Check which loaded instructions applied to the task and which took precedence. Observe a relevant task to assess whether the agent followed them. Check permissions, approvals and other environmental controls separately. A blocked action alone cannot show the agent chose to comply. Limit conclusions to the conditions observed. [`04-candidate/deliverables/pre_README-powerusers.md` § Check adoption](../deliverables/pre_README-powerusers.md#check-adoption)

## Known delivery defects

Checking all five files under the former installation mapping exposed two defects. The guide destinations in that mapping no longer govern adoption. The results establish no failure count for a future distribution. [DEC-014 — Conventional Candidate stage with a five-file staging boundary](../../docs/decisions/DEC-014-conventional-candidate-stage-with-a-five-file-staging-boundary.md#dec-014--conventional-candidate-stage-with-a-five-file-staging-boundary)

- **Guide links — open.** Both guides linked to `pre_*` filenames. All 46 occurrences resolved in staging. The mapped package lacked those names, so 15 occurrences in the adoption guide and 31 in the practical guide failed.
- **License reference — open.** Separately, the adoption guide's `../../LICENSE` reached the engineering repository's [`LICENSE`](../../LICENSE) in staging and escaped the mapped package. It is outside the count of 46.

No remedy has been selected. Reproduction alone authorizes no correction. Keep each defect open until the affected references are verified to work in all applicable contexts or the requester accepts another disposition. Include staging when checking a correction. A filename substitution can move a failure from one layout to another.

### Reproduce the historical observations

The following SHA-256 checksums identify the five files in [`04-candidate/deliverables/`](../deliverables/) at the versions assessed in December 2026. They were calculated from the raw bytes when reproducing the findings.

```text
3d7b6c240e0f4b02713d166662d7d95ec74985b9939b23838863acd596407e81  pre_AGENTS.md
918b1c90559355ef78f33fdf3562f2b021ef8bdfd8a5c8415e5decd44934de55  pre_CLAUDE.md
66123261ca6f1effc1cff6e696db866816af485a2ffeb6c85f8566464a3eb277  pre_README-powerusers.md
6d660d41862c6b74d211eff2baffda78bc0aab9e9936e0260cd8a44e2dd93988  pre_README.md
b4969a81a9379671f7cbbd5d78a6df9c1414a8d26545fc0c584736e4c15a0888  pre_copilot-instructions.md
```

To identify matching copies, run `shasum -a 256 pre_*.md` in the staging directory. If the files have changed, look for earlier copies in the available history. For example, from the repository root use `git log -- 04-candidate/deliverables/` and compare `git show <revision>:<path> | shasum -a 256` for each file. Checksums can identify a copy but cannot restore missing contents.

Map the matching files unchanged into an otherwise empty directory or its in-memory equivalent. Use root `AGENTS.md`, root `CLAUDE.md` and `.github/copilot-instructions.md`. Place the adoption guide at root `README.md` and the practical guide at root `README-powerusers.md`. Leave the repository license outside this package.

Resolve the same literal Markdown destinations from each staged guide and its mapped copy. Check requested headings in both layouts and the two bridge targets from their mapped locations. Count each relative cross-file link to a `pre_*` name outside code blocks, including repeated links. Check the license reference separately against the repository root in staging and the package boundary in the mapped layout.

For a later version, [verify delivery in its own contexts](#verify-delivery-by-context). Applying the old mapping to different contents gives a new comparison and leaves the historical results unchanged.

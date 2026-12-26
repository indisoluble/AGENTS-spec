# Candidate delivery

## Staged files and their roles in adoption

Candidate maintains these five files in [`04-candidate/deliverables/`](../deliverables/). All five belong to the intended distribution package. The installation paths below are relative to the adopting project. The future distribution repository's layout and filenames remain undecided. [`docs/architecture.md` § Candidate stage and consumer package](../../docs/architecture.md#candidate-stage-and-consumer-package)

| Staged source | Use in adoption |
| --- | --- |
| [`04-candidate/deliverables/pre_AGENTS.md`](../deliverables/pre_AGENTS.md) | Install the operating contract as root `AGENTS.md`. No other instruction file is needed from the package when no bridge applies. |
| [`04-candidate/deliverables/pre_CLAUDE.md`](../deliverables/pre_CLAUDE.md) | For Claude Code, add root `CLAUDE.md`. |
| [`04-candidate/deliverables/pre_copilot-instructions.md`](../deliverables/pre_copilot-instructions.md) | For GitHub Copilot, add `.github/copilot-instructions.md`. |
| [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) | Consult the adoption guide for setup, precautions and first use. |
| [`04-candidate/deliverables/pre_README-powerusers.md`](../deliverables/pre_README-powerusers.md) | Consult the practical guide for examples, compatibility and adoption checks. |

Adopters can use the guides without installing them or replacing their project's `README.md`. This mapping prescribes no location for optional local copies.

Check the replacement precautions for the contract and each applicable bridge. Before overwriting instructions, the person responsible for adoption must review and confirm which practices, conventions and workflows to retain or replace. Verify any project facts found only in the old files and preserve them in appropriate project documentation before replacement. Retained rules belong in authoritative instruction files as compatible additions or part of an explicitly authorized adaptation. [`04-candidate/deliverables/pre_README.md` § Get started](../deliverables/pre_README.md#get-started)

## Verify delivery by context

Choose checks for the change and the claims at issue. Identify the files and versions involved and follow the affected references where readers or tools use them. For a failure, record the layout, referring file, literal target, intended destination and what happened. Distinguish a missing file or heading, a path outside the package and a reference that reaches the wrong content. [`docs/conventions.md` § Verifying documentation](../../docs/conventions.md#verifying-documentation)

### Engineering staging

Compare the directory with the [five staged files](#staged-files-and-their-roles-in-adoption). Check each file's contents against its role. Follow guide links from the staged guides to the intended files and headings. For instance, the link labelled `.github/copilot-instructions.md` should open the staged Copilot bridge. Its label tells the reader where to install it. Resolve the bridges' own targets from their installed locations. Failure to resolve those paths from staging alone is expected.

Check that the date and upstream URL in the Copilot header match the contract's. These identify the stated release and origin. Different revisions can share both values. Claude's import needs no corresponding header. Check that readers can adopt and use the package without following the origin URL. Even an optional link to an engineering explanation would cross the consumer boundary.

For [PR1](../../02.0-formulation/deliverables/baseline.md#established-product-requirement), read the delivered contract on its own. Under the current [R5](../../02.0-formulation/deliverables/baseline.md#r5) explanation, check that every generic operating duty is recoverable without a guide, bridge policy or the engineering tree. This inspection alone cannot establish loading or behavior.

### Future distribution

Once the intended layout is established, check the actual package as consumers will obtain it. Compare all five files with their staged sources. Follow the links between guides and use the adoption instructions to identify the files to copy and their destinations. Verify the license destination separately. A link that works between staged files may fail if either file moves.

For any authorized adaptation, recheck affected references, instructions and provenance in proportion to the change and the claim. For example, if a transformation changes an instruction, evidence of behavior with the staged wording alone cannot establish equivalent behavior with the new wording. Identify what remains supported and what needs fresh evidence.

### Adopting project

Check the actual contract and applicable bridges at the [project paths](#staged-files-and-their-roles-in-adoption) against the intended files. Check [bridge targets and loading](#diagnose-a-delivery-or-loading-issue) where applicable. Distinguish a link to the adoption guide from a reference to the project's own documentation. For example, a link intended for the guide's *Get started* section could open the project's `README.md`. Even a matching heading would be insufficient if it explained how to build the project.

## Known delivery defects

**Historical reproduction.** Start with an empty temporary directory or its in-memory equivalent. Map the five staged files from the version under assessment into it without editing their contents. Use all three [instruction paths](#staged-files-and-their-roles-in-adoption), including the `.github/` directory. Place the adoption guide at root `README.md` and the practical guide at root `README-powerusers.md`. This reproduces the earlier installation mapping. It prescribes neither current guide installation nor future distribution.

Resolve the same literal Markdown destinations from each staged guide and from its mapped location. Check requested headings in both layouts and the two bridge targets from their mapped locations. Count guide link occurrences outside code blocks, including repeated links.

- **Guide links — open.** All 46 relative cross-file links to `pre_*` names reached their targets in staging. Under the mapping those names were absent, affecting 15 occurrences in the adoption guide and 31 in the practical guide.
- **License reference — open.** Separately, the adoption guide's `../../LICENSE` reached the engineering repository's [`LICENSE`](../../LICENSE) in staging but escaped the mapped package. This is outside the count of 46.

These observations establish no failure count for a future distribution. No remedy has been selected. Keep both defects open pending verification of the affected guide links and license destination in their applicable contexts or another disposition accepted by the requester. Check that any eventual correction preserves staging where required. A filename substitution alone can move a failure there.

## Diagnose a delivery or loading issue

Compare the installed file with its source. Trace differences back to staging, accounting for any intervening distribution changes where applicable. Record discrepancies between Candidate and the selected Design and track their remediation status. Compare the applicable bridge with [`03.0-design/deliverables/delivery-and-portability.md` § Why the bridges differ](../../03.0-design/deliverables/delivery-and-portability.md#why-the-bridges-differ).

- From root `CLAUDE.md`, Claude Code's native `@AGENTS.md` import targets the local root contract.
- From `.github/copilot-instructions.md`, Copilot's `../AGENTS.md` link identifies that same contract. The bridge explicitly directs reading and following it within the tool's hierarchy and permissions. The link alone does not establish automatic inclusion.

Neither bridge adds operating policy or a common response to loading failure. An unloaded contract cannot govern that failure. Actual tool and requester instructions apply.

When revising a bridge, check the [staged content and provenance](#engineering-staging) as well as the [installed target](#adopting-project). If the change affects setup or diagnostics, check the corresponding explanation in both guides. [`04-candidate/docs/consumer-guides.md` § Meaning and evidence checks](consumer-guides.md#meaning-and-evidence-checks)

Provider documentation describes supported capabilities. Check its date and applicability to the target interface and configuration. Use diagnostics and observations in that environment to distinguish discovery of a file from inclusion of its instructions. Which instructions actually loaded, which applied to the task and which took precedence? Seeing a file listed alone cannot settle those questions. [`03.0-design/deliverables/delivery-and-portability.md` § Installed paths and provider discovery](../../03.0-design/deliverables/delivery-and-portability.md#installed-paths-and-provider-discovery)

Observe a relevant task to assess whether the agent followed the instructions. If a tool blocked an action, that result alone cannot show the agent chose to comply. Where enforcement matters, check permissions, approvals and other environmental controls separately. Limit conclusions to the conditions observed. [`04-candidate/deliverables/pre_README-powerusers.md` § Check adoption](../deliverables/pre_README-powerusers.md#check-adoption)

If only part of the contract appears to load, investigate the effective limit and what other instructions share it. For a proposed contract wording change, check the portability target, actual headroom and scope of accepted wording trade-offs. [`04-candidate/docs/maintaining-candidate.md` § Keep the contract self-contained and portable](maintaining-candidate.md#keep-the-contract-self-contained-and-portable) · [`04-candidate/docs/maintaining-candidate.md` § Decide how to express the solution](maintaining-candidate.md#decide-how-to-express-the-solution)

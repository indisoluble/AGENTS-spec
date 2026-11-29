# Candidate delivery

## Staged and installed files

Use the installed locations below when resolving adopting-project paths.

| Staged source | Intended location in the adopting project |
| --- | --- |
| [`04-candidate/deliverables/pre_AGENTS.md`](../deliverables/pre_AGENTS.md) | `AGENTS.md` |
| [`04-candidate/deliverables/pre_CLAUDE.md`](../deliverables/pre_CLAUDE.md) | `CLAUDE.md` |
| [`04-candidate/deliverables/pre_copilot-instructions.md`](../deliverables/pre_copilot-instructions.md) | `.github/copilot-instructions.md` |
| [`04-candidate/deliverables/pre_README.md`](../deliverables/pre_README.md) | `README.md` |
| [`04-candidate/deliverables/pre_README-powerusers.md`](../deliverables/pre_README-powerusers.md) | `README-powerusers.md` |

## Check staged and installed references

Check that consumer guide links reach the intended files and headings from the staged location. Then copy the five files without editing them into an empty temporary directory at the installed paths above. Follow the guide references from their installed locations and check the bridge targets there. For each failure, record the layout, referring file, literal target, and whether the target is missing, leaves the package, or lacks the requested heading.

For PR1, read the delivered contract on its own and check that every operating duty is recoverable without a guide, bridge policy, or the engineering tree. [`02.0-formulation/deliverables/baseline.md` § R5](../../02.0-formulation/deliverables/baseline.md#r5)

## Known delivery defects

The adoption and practical guides link to `pre_*` files that resolve in staging and break after installation. The adoption guide's `../../LICENSE` reaches the repository license in staging and escapes the installed package. Both defects remain open until the installed guide links and license destination are verified or the requester accepts another disposition. [`LICENSE`](../../LICENSE)

## Diagnose a delivery or loading issue

Use the installed layout to check that Claude's native `@AGENTS.md` import points to the root contract from `CLAUDE.md`, and that the Copilot bridge directs reading and following the same contract through `../AGENTS.md` from `.github/copilot-instructions.md`. Compare the files with the selected bridge design. Record a Candidate discrepancy when the artifact differs from the specification. [`03.0-design/deliverables/delivery-and-portability.md` § Why the bridges differ](../../03.0-design/deliverables/delivery-and-portability.md#why-the-bridges-differ)

When the installed files match Design, inspect the adopting project's paths, interface, and configuration. A resolving link establishes the path. Use provider guidance and available diagnostics or observations to distinguish discovery, inclusion, precedence, and actual application in the target environment. [`03.0-design/deliverables/delivery-and-portability.md` § Installed paths and provider discovery](../../03.0-design/deliverables/delivery-and-portability.md#installed-paths-and-provider-discovery) · [`04-candidate/deliverables/pre_README-powerusers.md` § Check adoption](../deliverables/pre_README-powerusers.md#check-adoption)

For a proposed contract wording change, check the portability target and the scope of accepted wording trade-offs as part of the wording review. [`04-candidate/docs/maintaining-candidate.md` § Clarify Candidate wording](maintaining-candidate.md#clarify-candidate-wording)

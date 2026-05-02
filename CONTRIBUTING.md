# Contributing to CRXray

Thanks for considering a contribution. CRXray is in the planning phase, so the most useful contributions today are not pull requests of code — there isn't much code yet. They are:

## What's most useful right now

1. **Read [`docs/PROPOSAL.md`](docs/PROPOSAL.md) and push back.** The architecture, scoring model, sub-score weights, LLM-tier design, sustainability plan, and license choices are all up for debate while it's still cheap to change them. Open issues with disagreements, sharper framings, or alternative architectures.
2. **Pointers to live extension-risk services we may have missed.** The proposal frames "every public service shut down or went B2B" as motivation. If something free and public still exists, this proposal needs to know about it before duplicating effort.
3. **Real-world test corpora.** Lists of extensions with known verdicts, ideally with rationale, that any future CRXray scoring model should reproduce. The [LinkedIn audit's 6,222-entry probe list](https://github.com/jaylane/linkedin-spyware-analysis/blob/main/probed-extension-ids.txt) is one such corpus; others welcome.
4. **Adversarial-resilience design** for the LLM tier. Specifically: how to make the LLM analyser robust against prompt injection from malicious extensions. (See proposal §4.5.)
5. **Governance / funding contacts.** The hardest unsolved problem. If you have a path to a Mozilla / OTF / Sloan / Linux Foundation conversation, please get in touch by opening a (non-public, brief) issue.

## What's premature

- Implementation PRs against architectures that aren't decided yet. Open an issue first to align before writing code.
- Adding dependencies to the (currently empty) codebase. Once code lands, the project is committed to a stdlib-bias for the analyser to keep it auditable.
- Choice-of-language wars. Backend language is TBD; the proposal is language-agnostic. The LinkedIn audit's Phase-1 scripts are Python; production CRXray may or may not be.

## Code of conduct

This is a security-research project that involves making negative claims about specific software publishers. The bar for behaviour is high:

- Be specific. "X extension does Y, with this evidence" is publishable. "Sus vibes" is not.
- Disclose conflicts. If you work for an extension publisher, an extension-risk vendor, or a competitor of any of those, say so when filing issues that involve them.
- Don't dox extension authors. Concentration analysis (e.g. "this author published 20 LinkedIn-probing extensions") is fair game; finding their home address is not.

## Reporting security issues

If you think you've found a security issue *in CRXray itself* (not in an extension CRXray would analyse), please email the maintainer rather than opening a public issue. A formal security-policy file will land once there's running code to attack.

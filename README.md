# ChangelogGate app

A single-page web app for the **ChangelogGate** Intelligent Contract on GenLayer Studio: "will upgrading this package break something?"

You add upgrades as `package | current | target | changelog link`. GenLayer validators read the changelog and list the breaking changes between the two versions. The model only extracts them; plain code in the contract decides which lie in range, checks that every version and quote is really on the page, and sets the verdict (`REVIEW_NEEDED`, `NO_BREAKING_LISTED` or `UNKNOWN`, which is never treated as clear). The app then applies your policy (block on breaking changes, or strict) and shows the evidence.

- Contract: `0xDef7Eb7dB3B39236798bfe7dd1fAf6e790f7B57b` (GenLayer Studio, GenVM v0.4). Source and tests: the `changeloggate` repo.
- Needs MetaMask on the GenLayer Studio network and a little Studio GEN for fees.
- A write is only reported as done after the app reads the change back from the contract. If the fee estimate fails three times, nothing is sent.
- "Clear" only means clear according to the changelog page; only its first 14,000 characters are read.

Try it: connect, press **Load example**, **Add to chain**, then **Check all not-yet-checked**.

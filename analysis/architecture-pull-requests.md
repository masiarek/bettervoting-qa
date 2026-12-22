# Architecture changes under review

**22 December 2026** · [BetterVoting main at 176a970](https://github.com/Equal-Vote/bettervoting/tree/176a970b5a046022421edf63b4719520bc780839) · [Current open pull requests](https://github.com/Equal-Vote/bettervoting/pulls)

Start with [How BetterVoting works](../docs_proposals/developers/architecture.md) for the code as it stands. This reading list covers selected pull requests (PRs) that were open on the date above. A PR describes a proposed change. Check its current status before relying on it.

## How one counting change reaches three screens

Consider two STAR ballots for candidates `A,B,C,D`. The first gives `5,5,5,4` and the second gives `5,5,5,5`. For a runoff between A and B, **both voters gave the finalists equal scores**. Which ballots enter the count in the first place?

| Measure | [Current STAR code at 176a970](https://github.com/Equal-Vote/bettervoting/blob/176a970b5a046022421edf63b4719520bc780839/packages/backend/src/Tabulators/Star.ts) | [Proposed blank-only rule in #1820](https://github.com/Equal-Vote/bettervoting/pull/1820/files) |
| --- | --- | --- |
| Ballots counted | 1 | 2 |
| Abstentions | 1, the all-five ballot | 0 |
| Total stars for A, B, C, D | 5, 5, 5, 4 | 10, 10, 10, 9 |
| Preference votes for A and B | 0 and 0 | 0 and 0 |
| Equal support at five stars | 1 ballot | 2 ballots |
| Share among voters with a preference | Undefined | Undefined |

[The current abstention check](https://github.com/Equal-Vote/bettervoting/blob/176a970b5a046022421edf63b4719520bc780839/packages/backend/src/Tabulators/Util.ts#L26-L34) treats an identical score for every candidate as an abstention in STAR. [PR #1820](https://github.com/Equal-Vote/bettervoting/pull/1820) proposes setting aside only a completely blank vote as an abstention. The proposed column is a calculation from the changed rule. The actual pair of finalists can depend on the tiebreak.

**A useful review test** is to compare the same two rows in the saved election, the Sandbox chart and its downloaded report. For each runoff, the two preference counts plus equal support must add up to `summaryData.nTallyVotes`. An equal-support histogram should add up to the equal-support count. When nobody expresses a preference, a dash in the finalist percentage column avoids dividing by zero.

Three changes need to agree if they land together.

1. [#1820 · Ballot classification](https://github.com/Equal-Vote/bettervoting/pull/1820/files) changes `makeAbstentionTest`. In the existing [14-row STAR test](https://github.com/Equal-Vote/bettervoting/blob/176a970b5a046022421edf63b4719520bc780839/packages/backend/src/Tabulators/Star.test.ts#L118-L141), the expected counts change from 6 tallied and 6 abstentions to 10 tallied and 2 abstentions. Both versions reject 2 out-of-range rows.
2. [#1861 · Sandbox reports](https://github.com/Equal-Vote/bettervoting/pull/1861/files) supplies in-memory ballots to the results widgets and adds downloadable STAR reports. Check the filters in `SandboxResults.tsx` and `sandboxStarReport.ts` against the backend rule.
3. [#1863 · Equal Support by Score](https://github.com/Equal-Vote/bettervoting/pull/1863/files) adds a per-seat breakdown and explains runoffs with no preferences. Its `STAREqualPreferencesWidget.tsx` also filters all-equal scores. Recheck `star-equal-support.spec.ts` and `sandbox-reports.spec.ts` if the counting rule changes.

One way to keep these views consistent is to share the ballot classification rule and run both examples above through the backend and the UI tests. For Bloc STAR, repeat the check with each seat's own finalists.

## Other changes worth tracing

| Start here | What the proposal changes | What to compare |
| --- | --- | --- |
| [#1759 · Preliminary results](https://github.com/Equal-Vote/bettervoting/pull/1759/files) | Separates permission to reveal preliminary results from the act of revealing them. | Follow `resultsAreRevealed` from election settings into the results and anonymized ballot endpoints. Test both while voting is open and after it closes. |
| [#1821 · Ballot submission channels](https://github.com/Equal-Vote/bettervoting/pull/1821/files) | Gives an election a way to specify which submission channels it accepts. | Compare the voting page, `castVoteController` and `allowedSubmitTypes.test.ts` for a browser vote and an administrator upload. |
| [#1832 · Counting documentation](https://github.com/Equal-Vote/bettervoting/pull/1832/files) | Adds a method-by-method explanation and pseudocode for contributors. | Check the STAR examples against the [tabulator tests](https://github.com/Equal-Vote/bettervoting/tree/176a970b5a046022421edf63b4719520bc780839/packages/backend/src/Tabulators) and the version of the abstention rule being documented. |

## How to read a series of dependent PRs

The proposed payment flow is a useful example. Only the first branch in this series targeted `main` directly when reviewed. Each later PR was based on the previous branch.

1. [#1788](https://github.com/Equal-Vote/bettervoting/pull/1788) checks entitlements when the manager finalizes an election.
2. [#1790](https://github.com/Equal-Vote/bettervoting/pull/1790) adds a checkout endpoint and a shared product catalog.
3. [#1792](https://github.com/Equal-Vote/bettervoting/pull/1792) handles payment notifications and records fulfillment.
4. [#1794](https://github.com/Equal-Vote/bettervoting/pull/1794) adds the manager's payment screens.

On GitHub, check the base branch near the PR title. **Files changed** compares that proposal to its base. For example, read the entitlement check in #1788 before tracing how #1794 displays a cost. That explains why the screen can call code absent from its own diff.

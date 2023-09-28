# Sweepstakes

The inaugural competition scheme of Drift-Competitions manifests as a promotional giveaway/sweepstakes, meticulously crafted with various entry methods to foster an inclusive, economically Sybil-proof ecosystem.

## Table of Contents
- [Overview](#overview)
- [Competition Scheme](#competition-scheme)
- [Entry Mechanism](#entry-mechanism)
- [Prize Allocation](#prize-allocation)
- [Carry Over Mechanism](#carry-over-mechanism)
- [Sponsorship and Prize Funding](#sponsorship-and-prize-funding)
- [Winner Selection Formulation](#winner-selection-formulation)
- [Prize Buckets Formulation](#prize-buckets-formulation)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Overview
Drift-Competitions is a pioneering initiative that infuses competitive elements into the Drift Protocol ecosystem. The program is engineered to uphold fairness, transparency, and active engagement among participants.

## Competition Scheme
The first competition scheme unfolds as a multi-round promotional sweepstakes. Each round culminates in the random selection of a winner and a prize from a predetermined prize bucket. The prize, an insurance fund stake, is chosen using the Switchboard Verifiable Random Function (VRF). Winners can trigger a protocol transfer of the stake from the sponsor upon claiming their prizes.

## Entry Mechanism
Participants have multiple avenues for entry:
1. Taker volume on markets in [protocol-v2](https://github.com/drift-labs/protocol-v2), as captured through snapshots of the UserStats account.
2. Sending a Solana transaction requesting an additional entry. To preserve fairness and deter abuse, only one entry request instruction per transaction is allowed. This measure inhibits sophisticated participants from manipulating the entry process, establishing an economically Sybil-proof environment. The sybil resistance stems from the anticipated number of outstanding tickets at the round's end and the subsequent expected value of the prize.

The sponsor delineates the maximum entries per competitor.


## Carry Over Mechanism
Participants not selected to win in a particular round can carry over half of their entries to the succeeding round, indefinitely. For example, a participant with 100 entries in round 1 would retain 25 entries by round 3, assuming no additional entries were claimed in the interim.

## Winner Selection
The winner is ascertained by randomly selecting an entry from the total pool of entries. Hence, participants with a higher number of entries stand a better chance of being selected. The random number for the prize/winner selection is generated in a single request, derived from the Switchboard VRF.

## Prize Allocation
In every round, a winner is chosen and a prize is selected based on the sponsor's defined parameters. The essential randomness for these selections is derived from the Switchboard VRF, ensuring a provably fair process.

## Prize Buckets Formulation
Currently, the prize buckets are defined as `[min(1000, max_prize/10), min(5000, max_prize/2), max_prize]`.

The odds are formulated based on their relative size to one another (with integer rounding):
`Odds = sum(prizes)/prizes[i] in sum(prizes)`

For instance, if the max prize equals `71,818`, the odds would be:

| Prize   | Odds       |
|---------|-------------|
| `1000`  | `78 in 95`  |
| `5000`  | `16 in 95`  |
| `71,818`| `1 in 95`   |


## Sponsorship and Prize Funding
The prize bucket for each round is contingent on the sponsor's stake balance. Should the balance dip below a specified threshold, the round may offer limited or no prizes. This arrangement aligns the interests of the sponsor with the sweepstakes, fostering a mutually beneficial relationship.

## Contributing
Your contributions are highly valued! Whether it's reporting bugs, suggesting enhancements, or enriching the documentation, we appreciate your help. Feel free to open an issue, pull request, or discussion, or reach out to other contributors.

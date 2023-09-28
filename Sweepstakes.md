# Sweepstakes

The inaugural competition scheme takes the form of a promotional giveaway / sweepstakes, designed with multiple entry methods to ensure an inclusive, economically Sybil-proof ecosystem.

## Table of Contents
- [Overview](#overview)
- [Competition Scheme](#competition-scheme)
- [Entry Mechanism](#entry-mechanism)
- [Prize Allocation](#prize-allocation)
- [Carry Over Mechanism](#carry-over-mechanism)
- [Sponsorship and Prize Funding](#sponsorship-and-prize-funding)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Overview
Drift-Competitions is an initiative that brings competitive elements into the Drift Protocol ecosystem. Through the creative use, the program aims to ensure fairness, transparency, and engagement among participants.

## Competition Scheme
The first competition scheme introduced is a promotional sweepstakes. Every round of the competition yields a winner and a randomly selected prize bucket. The prize comes in the form of an insurance fund stake, selected using the Switchboard Verifiable Random Function (VRF). The protocol then transfers the stake to the winners who come forward to claim their prizes.

## Entry Mechanism
Participants can enter through multiple methods:
1. Taker volume on markets in [protocol-v2](https://github.com/drift-labs/protocol-v2), counted via snapshots of the UserStats account.
2. Sending a Solana transaction requesting an additional entry. To uphold fairness and prevent abuse, the limit is set at one entry request instruction per transaction. This mechanism deters sophisticated participants from exploiting the entry process, thereby providing an economically Sybil-proof environment. The sybil resistance is derived from the expected number of outstanding tickets at the round's terminal and the expected value of the prize thereafter.

The sponsor also sets the parameter of max entries per competitor. 

## Prize Allocation
In every round, one winner is chosen and the prize is selected based on the parameters set forth by the sponsor. The randomness required for these selections is sourced from the Switchboard VRF, ensuring a provably fair process.

## Carry Over Mechanism
Participants not selected to win a particular round get to carry over half of their entries from the previous round to the next, in perpetuity. For instance, a participant with 100 entries in round 1 would retain 25 entries by round 3, assuming they haven't claimed more in the interim.

## Sponsorship and Prize Funding
The prize bucket for each round is contingent on the sponsor's (protocol's) stake balance. If the balance falls below a predefined threshold, the round may have limited or no prizes. This setup aligns the interests of the sponsor with the sweepstakes, ensuring a mutually beneficial arrangement.

Formula for prize buckets:

Currently, implemented as three buckets `[min(1000, max_prize/10), min(5000, max_prize/2), max_prize]`

The odds are based on their relative size between one another (with integer rounding): 
`Odds = sum(prizes)/prizes[i] in sum(prizes)`

For example if the max prize = `71,818`, the odds would be:

| Prize  | Odds      |
|--------|------------|
| `1000`   |`78 in 95`  |
| `5000`  |`16 in 95`  |
| `71,818` | `1 in 95`   |


## Contributing
Your contributions are welcome! Whether reporting bugs, suggesting features, or adding to the documentation, we appreciate your help. Please open and issue/pull-request/discussion or reach out to other contributors.
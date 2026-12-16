# BOSS 2027 — P4: Bitcoin without secp256k1 (wallet)

This repository starts empty on purpose. It is one of your group's three repositories for
the P4 group project, and the one where **you** decide the language, the framework, the
structure and the dependencies:

| Deliverable | Where |
|---|---|
| **BIP** | a pull request to `BOSS-Challenge-2027/bips` |
| **Consensus implementation** | `BOSS-Challenge-2027/p4-<your gemstone>-core` |
| **Wallet** | **this repository** |

## The project

Five threads on delvingbitcoin.org argue, from different positions, that Bitcoin must be
able to spend coins without relying on secp256k1 — because of a quantum computer, or a
classical precomputation attack, or simply because a single assumption set is a bad place
to keep a trillion dollars. They agree on surprisingly little beyond that: a new SegWit
version with a hash-only commitment (no key path), probably. Whether the everyday scheme
is P-521, a hash-based signature, both in one leaf, or secp256k1 kept behind a hash;
whether broken ECC gets disabled automatically ("Tripwire"), by an opt-in bit, or never;
what a wallet's backup looks like when there is no xpub — those are open.

Your group is fixed: the four of you were grouped in the order you finished the onion
challenge, and you have to agree on one approach before anything else. How you get to
that agreement is part of what we evaluate. It is fine if another group picks the same
approach; it is not fine if your motivation reads like a summary generated from the
threads. We want your reasoning.

Your group ships one coherent answer, in three parts:

1. **A BIP.** PR to `BOSS-Challenge-2027/bips`. Standard BIP-2 format; the admins are your
   BIP editors and will assign a number when it is ready. The **Motivation** section is the
   heart of it and must take a position on each axis in the list below, citing what you side
   with and against. A motivation that only restates the quantum threat will be sent back.
2. **A consensus implementation** (`p4-<gemstone>-core`): the new output type / leaf / opcode validated in
   `src/script/interpreter.cpp` and friends, with unit tests and at least one functional
   test. CI must stay green — the existing script tests are your regression suite.
3. **A wallet** — here: any language, any framework, any dependencies:
   generates the new keys, creates the new outputs, spends them, and does it against your
   own Core build on regtest (signet is a bonus). The README must let a stranger build and
   run it. Usability is graded.

**Your motivation must take a position on at least these axes:**

- everyday signature scheme: larger curve (P-521? a Koblitz 512? Ed448?), hash-based
  (stateless vs stateful), lattice, or a hybrid — with the witness-size and
  verification-cost numbers you are accepting;
- whether standalone secp256k1 survives inside the new output type at all;
- leaf structure: separate ECC/PQC leaf versions, per-scheme opcodes, or key-prefix
  multiplexing — and what that means for disabling one scheme later;
- disabling broken ECC: mandatory Tripwire, opt-in flag, user-triggered, or none;
- wallet reality: HD derivation and backups, migration cost at today's UTXO count, and
  who sets the safe default — the protocol or the wallet.

You do not need to solve the "what about existing ECC-locked coins" question; every
thread explicitly declines to. Say that you decline to, and why.

**Scope.** There is no deadline; like every challenge here, do as much as you can, well.
Any dependency is allowed here and in the Core fork (a signature library, a wallet
framework, whatever gets you there). What we are looking at is how your group decides
and works together, how well the BIP argues its case, and whether a person can actually
use the wallet. Code quality matters less than those. Say in the BIP what you simplified.

## Reading list

Start with these five threads — read the replies, not just the first post; the
objections are the material:

- https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338
- https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485
- https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559
- https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588
- https://delvingbitcoin.org/t/exploring-p-521-for-bitcoin-bip-32-schnorr-and-musig2/3723

Then go further. The discussion is not confined to these threads: look for related
topics on delvingbitcoin.org, on the bitcoin-dev mailing list, in GitHub issues and PRs
(bitcoin/bips, bitcoin/bitcoin, bitcoin-core/secp256k1), and yes, on Twitter, where a lot
of the arguing happens. Cite what you used. For format: BIP-2; for what a cryptographic
BIP looks like done well: BIP-340 and BIP-341; for derivation: BIP-32.

## Rules

Your repositories are public. Everything on GitHub: issues for coordination, PRs for every
change, one approval from a teammate before merge, nobody pushes to `main` (the branch is
protected). Set up your own contribution norms early. Review each other's work seriously —
at the end you will be asked which reviewers made your work better, and they will be asked
the same about you. Other groups will test your wallet; test theirs.

## What the wallet has to do

A person who is not in your group should be able to clone this repository, follow the
README, and:

1. create keys for your new output type (and back them up — say what the backup is);
2. receive coins to one of your new outputs on regtest, using your group's Core build;
3. spend from one of those outputs;
4. understand what happened — addresses, balances, transaction ids — without reading code.

Command line, GUI, web, mobile — any form is fine. **Usability is graded**: other groups
will be asked to build and use it and tell us how that went. Replace this README with your
own as soon as you have something to say.

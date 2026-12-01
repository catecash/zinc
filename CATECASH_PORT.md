# Catecash port status

This public fork is a starting point for a Catecash NFT and token launchpad. The
upstream ZINC library defines Zcash shielded memo envelopes and an NFT metadata
profile. Forking it does not make ZINC assets valid on Catecash or provide a
minting service, ownership indexer, marketplace, or wallet integration.

## Current compatibility findings

- Catecash is an independent chain with its own genesis and network identities.
  Asset IDs and transaction references must include that identity; a Zcash
  inscription must never be interpreted as a Catecash inscription.
- Catecash's current browser wallet constructs Ironwood outputs with empty memos.
  It needs explicit memo creation, user review, signing, and receive-side display
  before it can mint or transfer a shielded memo-based collectible.
- ZINC's registry scanner targets Zcash Orchard. Catecash Ironwood needs a
  Catecash-specific scanning and indexing implementation. A public indexer
  cannot read encrypted memos without the relevant viewing capability.
- The separate ordinal tools fork targets transparent Zcash transactions and
  `zcashd` RPC. It is reference code for an inscription viewer, not a Catecash
  launchpad or safe public server. Its wallet and private-key RPC controls must
  not be exposed through a public endpoint.

## First implementation milestones

1. Define a versioned Catecash memo envelope and NFT profile, including chain
   identity, content hashes, ownership rules, and test vectors. Keep the
   original ZINC wire format identifiable as Zcash-specific.
2. Add memo-capable Ironwood send and receive support to the Catecash browser
   wallet, with a testnet mint and transfer demonstrated end to end.
3. Build a reorg-aware Catecash indexer that verifies mint and transfer history
   from the chain and documents how registry viewing capability is handled.
4. Specify a separate transparent inscription and ordinal model for Catecash.
   Port only the read-only decoder/viewer pieces needed from the ordinal tools.
5. Define fungible token deploy, mint, and transfer rules and deterministic
   balance replay. Add launchpad and marketplace flows after independent
   indexers agree on test vectors.

No Catecash token or NFT protocol is live as a result of this fork.

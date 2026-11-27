# PQ-BSV (retired)

**The code that used to be here was not cryptography. Do not use it, from this repository's history or any copy.**

It has been removed. This note says what was wrong, for anyone who has a copy.

## What was wrong (commit `d13d462` and earlier)

* `verifyECDSA` returned `true` for any input of 70 to 73 bytes.
* `verifyMLDSA` and `verifySLHDSA` only compared part of the "signature" with a SHA-512 hash of the message and the
  public key. Anyone could build an accepted signature without a private key.
* `verifyHybrid` passed if either check passed, so junk was accepted.
* Keys were random bytes or hashes, not ML-DSA, SLH-DSA or secp256k1 key pairs. Addresses were not valid
  Base58Check.
* The script templates used opcodes that Bitcoin SV does not define. Funds sent to outputs built from them could be
  lost.

If you used it:

* Treat every signature check it made as meaningless. Stop relying on past results and review any decision based on
  them.
* Do not send funds to any address or script it produced.
* Do not install a package named `pq-bsv` because of the old instructions. No package of that name was on the npm
  registry when this was written (2026-11-27), so one appearing there is not this project's code.

## Where to look instead

* [ml-dsa-js](https://github.com/codenlighten/ml-dsa-js): ML-DSA and ECDSA signing in JavaScript, built on the
  `@noble` libraries (`@noble/post-quantum` reports no independent audit).
* [pq-signatures-demo](https://github.com/codenlighten/pq-signatures-demo): a hybrid Ed25519 + ML-DSA-65 signing demo
  in Rust, checked against NIST test vectors. A demonstration, not an audited library.

## What remains

[docs/roadmap.md](docs/roadmap.md) holds early design notes on a post-quantum migration. Nothing in it is implemented
here.

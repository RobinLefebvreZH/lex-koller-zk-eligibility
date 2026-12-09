# Lex Koller ZK Eligibility

Zero-knowledge proof of Lex Koller (BewG) eligibility for tokenised Swiss real estate shares, checked by a CMTA RuleEngine rule.

> **Status:** research prototype. Not audited. Synthetic data and test networks only. Nothing in this repository is legal, tax or investment advice.

## Why this exists

Tokenised shares of a Swiss residential real estate company may only reach holders who are not persons abroad under the Lex Koller (BewG), unless an authorisation exists. Today, platforms enforce this by writing identity claims next to each wallet, so the whole market can read them. This project replaces that public claim with a zero-knowledge proof: the ledger learns that the holder is eligible, and nothing else. The issuer still knows its investors and can answer the cantonal authority, because privacy is gained towards the market, not towards the State.

The design follows the working paper *Proving Eligibility Without Disclosure* by Robin Lefebvre, included in [docs/paper/](docs/paper/) as PDF and Word files, with the provisions it cites in full in French. It is an ongoing working paper, updated as regulation and technology evolve. It reports the Sepolia test of 8 December 2026 and discusses the draft revision of the Lex Koller put to consultation on 15 April 2026.

## Goal

A working proof of concept on Ethereum Sepolia, then a limited mainnet proof of concept once the audit and legal gates are passed. See [docs/PILOT.md](docs/PILOT.md).

## What is in this repository

- `src/BewGEligibilityRule.sol`: a rule for the CMTA RuleEngine that blocks any transfer to a wallet without a valid eligibility proof. The proof is a Semaphore v4 membership proof bound to the receiving address and to a time window.
- `script/Deploy.s.sol`: deploys the whole pilot on Sepolia in one run: an eligibility group on the official Semaphore deployment, the rule, the CMTA RuleEngine and an unmodified CMTAT v3.0.0 token. It never reads a private key from `.env`.
- `app/`: the local interface (`npm run ui`): attestation under Art. 5 BewG, zero-knowledge proof, revocation, mint and transfer, on one page.
- `test/`: Foundry tests (rule, and the full token stack with a mock verifier) and Node.js tests (BewG check, a real Semaphore proof checked against the circuit's verification key, the interface).

## What is deliberately not here (yet)

- A real credential. The attestation service evaluates synthetic answers; the swiyu e-ID comes later.
- Companies as holders, and with them the control test of Art. 6 BewG (one-third presumption). The pilot covers natural persons only.

## Sepolia deployment

| Contract | Address |
|---|---|
| BewGEligibilityRule | [0x62d4c25a8FA2774AE5075C36A5295118431BCA30](https://sepolia.etherscan.io/address/0x62d4c25a8FA2774AE5075C36A5295118431BCA30#code) |
| CMTA RuleEngine v3.0.0-rc7 | [0x27F02Afce9ec2050245a0E45955E900C5B85092d](https://sepolia.etherscan.io/address/0x27F02Afce9ec2050245a0E45955E900C5B85092d#code) |
| CMTATStandalone v3.0.0 | [0x02dE9A0ca8A7fe529873d683fd3bb4041d1becDF](https://sepolia.etherscan.io/address/0x02dE9A0ca8A7fe529873d683fd3bb4041d1becDF#code) |
| Semaphore v4 (official, shared), group 25 | [0xC10E5102A2Cc077BE3B9740Fc0Ad7e27Ff8E0245](https://sepolia.etherscan.io/address/0xC10E5102A2Cc077BE3B9740Fc0Ad7e27Ff8E0245#code) |

Deployed on 3 December 2026. Details in [deployments/sepolia.json](deployments/sepolia.json). Checked after deployment: the token reads from the RuleEngine, and the RuleEngine accepts calls from the token only. Test network only; no personal data is written to these contracts.

The source code of every contract above is verified on Etherscan: each link opens the **Contract** tab, where the published source can be read and compared with this repository. Semaphore is the official deployment, verified by its maintainers.

In this deployment the attestation service is the wallet that also acts as registrar in the crypto-shredding pilot (05). That is harmless on a test network; in a real deployment the two roles belong to separate services with separate keys.

## Design decisions

**CMTAT v3.0.0 rather than v3.3.0.** v3.0.0 is the last formally audited CMTAT release (Halborn, 2025). CMTA states that v3.1.0 to v3.3.0 were only checked with automated tools, which is not a substitute for an audit. The RuleEngine version used here (v3.0.0-rc7) is tested by CMTA against CMTAT v3.0.0, so nothing is lost. The switch was made before any deployment, when it cost nothing.

**The official Semaphore deployment on Sepolia.** The rule uses the Semaphore v4 contract that the Semaphore team (Ethereum Foundation) lists for Sepolia, rather than a deployment of our own. Because that contract is shared, the rule's constructor checks that the group it is given is administered by our attestation service; a wrong group id makes the deployment fail.

**Our own proof function, the official circuit files.** `app/proof.js` reproduces, line for line, `generateProof` of `@semaphore-protocol/proof` v4.14.5. The official package is not used because it pulls in a circuit test toolchain with known vulnerabilities and downloads the circuit files at run time. Here the circuit files come from the pinned npm package `@zk-kit/semaphore-artifacts` 4.13.0, the version the official code uses, checked by npm against the hashes in `package-lock.json`. The on-chain verifier rejects any proof that does not match the circuit, and the tests check our proofs against the circuit's verification key.

**RuleEngine built as CMTA builds it.** RuleEngine v3.0.0-rc7 imports a few interface files from CMTAT v3.3.0-rc4 and uses OpenZeppelin v5.7.0. They are taken from RuleEngine's own pinned submodules (`npm run setup:contracts`), so RuleEngine compiles exactly as CMTA tests it, while the token stays the audited CMTAT v3.0.0.

**Natural persons only.** Companies are refused by the attestation service. The control test of Art. 6 BewG needs the shareholder structure of the holder, which is a separate piece of work.

**Fixed values in capital letters.** The five values set once at deployment (`SEMAPHORE`, `GROUP_ID`, `SCOPE_BASE`, `EPOCH_LENGTH`, `ATTESTATION_SERVICE`) are written like constants, as Foundry's style checker recommends. Their public getters therefore carry the same names, for example `GROUP_ID()`. Changed before deployment, so no deployed contract is affected.

## Layout

```
src/BewGEligibilityRule.sol     the rule (own code, Apache-2.0)
script/Deploy.s.sol             Sepolia deployment of the whole pilot
app/                            local interface: BewG check, proofs, calls through Foundry's cast
test/                           Foundry tests (*.t.sol) and Node.js tests (test/js)
lib/                            audited dependencies as git submodules (pinned tags)
deployments/sepolia.json        deployed addresses (public data only)
docs/                           architecture, legal basis, sources, open questions
```

## Quick start

Requires [Foundry](https://getfoundry.sh) 1.10.1 or later and Node.js 22 or later.

```bash
git clone https://github.com/RobinLefebvreZH/lex-koller-zk-eligibility.git
cd lex-koller-zk-eligibility
npm run setup:contracts
forge test
npm install
npm test
```

`npm install` downloads about 270 MB, most of it the Semaphore circuit files (one per group size).

### Sepolia deployment

After copying `.env.example` to `.env` and filling it in, from an account that holds Sepolia ETH (its key in Foundry's encrypted keystore, never in `.env`):

```bash
forge script script/Deploy.s.sol --rpc-url sepolia --account <name> --broadcast --slow --skip-simulation --priority-gas-price 10000
```

The last option sets a minimum tip, in wei, so that the large token deployment does not sit unmined if Sepolia's base fee rises while it waits, which happened on 3 December 2026. A fixed maximum fee is deliberately not set: when the base fee rose some three thousand times between 3 and 8 December 2026, a capped command was rejected by the network.

Sepolia runs the Glamsterdam rules since 6 October 2026, which raise the cost of deploying contracts; `--skip-simulation` lets the node estimate gas under those rules. `--slow` sends one transaction at a time, which accounts upgraded to smart accounts (EIP-7702) require. Record the printed values in `deployments/sepolia.json`.

### Local interface

```bash
npm run ui
```

The terminal asks once for each keystore password (admin, attestation service, holders; Enter reuses the previous one), checks that the attestation keystore administers the group, then prints `http://127.0.0.1:8788`. From that page:

1. **attest** a holder: synthetic answers on nationality, domicile and permit are checked against Art. 5 BewG, then discarded. An eligible holder gets a Semaphore identity, added to the group by the attestation service;
2. **prove eligibility**: the holder's zero-knowledge proof is generated locally and sent from the holder's wallet. The chain learns that the holder is in the group, not who it is;
3. **mint** and **transfer** one share: the rule is checked first, so a blocked transfer costs nothing and shows the reason;
4. **revoke**: the attestation service withdraws eligibility at once and removes the holder from the group.

## Configuration

Copy `.env.example` to `.env` if you need local settings. `.env` is ignored by git and must never contain a private key or any other secret value. See [SECURITY.md](SECURITY.md).

## Known limitations

- **Small groups are not anonymous.** A proof hides which member made it, but with one or two members the answer is easy to guess. Real anonymity needs a group of many holders.
- **The attestation service sees the answers.** In the pilot they are synthetic and discarded after the check. With a real e-ID, the service would see the attributes until swiyu offers zero-knowledge predicates.
- **Revocation stops new receipts, not existing holdings.** A revoked holder keeps the shares it already has. What the issuer must do then is a legal question (docs/OPEN_QUESTIONS.md).
- **The local state folder holds the holders' Semaphore private keys** (`~/.local/share/lex-koller-zk-eligibility`, owner-only, excluded from Time Machine on macOS). In a real deployment each holder keeps its own key on its own device.
- **Keystore passwords sit in owner-only temporary files while the interface runs**, deleted when it stops. Anything running under your own macOS user could read them meanwhile.

## Legal basis

Every provision below is reproduced **in full, in French and German**, with links to the official source, in [docs/LEGAL_BASIS.md](docs/LEGAL_BASIS.md).

| Provision | Why it matters here |
|---|---|
| Art. 4 para. 1 lit. e BewG | Buying shares of an unlisted company whose real purpose is real estate counts as buying real estate. Each token transfer is therefore in scope. |
| Art. 5 BewG | Defines who is a person abroad. The predicate needs nationality, domicile and permit category only, never the name. |
| Art. 6 BewG | More than one third of capital or votes held by persons abroad creates a presumption of foreign control. Relevant when a holder is a company: out of the pilot's scope, companies are refused. |
| Art. 6, 7 and 8 FADP | Proportionality, privacy by design and data security: a public, permanent nationality claim is hard to justify when a proof achieves the same result. |
| Art. 7 AMLA | The issuer keeps the off-chain identification record anyway; the proof removes a publication, not a duty. |
| Art. 25 GDPR | The EU equivalent of privacy by design, relevant for EU investors. |

## Documentation

- [Paper](docs/paper/): the working paper behind this project
- [Pilot plan](docs/PILOT.md): Sepolia, then mainnet, with gates
- [Architecture](docs/ARCHITECTURE.md): components, flows, trade-offs
- [Legal basis](docs/LEGAL_BASIS.md): full legal texts (FR/DE) with sources
- [Sources](docs/SOURCES.md): every reused component and reference, with links, versions and licences
- [Open questions](docs/OPEN_QUESTIONS.md): legal uncertainties and technical bottlenecks

## Licence and attribution

Code and documentation are licensed under the [Apache License 2.0](LICENSE). The working paper in `docs/paper/` is licensed under [CC BY-ND 4.0](docs/paper/LICENSE.md): it may be shared with attribution, but not altered. Keep the [NOTICE](NOTICE) file and credit the author in any copy or derivative work. [TERMS.md](TERMS.md) sets out the attribution rules, Swiss law and the jurisdiction of the courts of Zurich. Contact: robin.lefebvre.zh@gmail.com. Third-party components keep their own licences ([docs/SOURCES.md](docs/SOURCES.md)).

## Author

Robin Lefebvre, Zurich. [github.com/RobinLefebvreZH](https://github.com/RobinLefebvreZH)

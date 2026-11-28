# Token-2022 Remittance Stablecoin

I am building a Token-2022 remittance stablecoin in Rust and Anchor. This repository is where I implement, test, and document the mint lifecycle, transfer-fee revenue, KYC account controls, confidential balances, and enforcement boundaries.

The project keeps my existing Anchor workspace and program ID. The on-chain program is in `programs/token-22-ct/`; the integration tests run against LiteSVM and a Token-2022 runtime that supports confidential-transfer (`zk-ops`) instructions.

## Architecture at a glance

![Token-2022 remittance stablecoin tests](docs/token22_tests.png)

## What I am implementing

### Generation 1 — public remittance mint

I initialize these fixed-size extensions before `InitializeMint2`:

1. `TransferFeeConfig` — applies a protocol fee to checked public transfers.
2. `MetadataPointer` — points to this mint account itself.
3. `DefaultAccountState(Frozen)` — new token accounts begin frozen.
4. `MintCloseAuthority` — permits decommissioning when the mint has zero supply.

I allocate the fixed-size mint with `ExtensionType::try_calculate_account_len::<MintState>`. `TokenMetadata` is variable length, so I calculate and fund its own TLV allocation and initialize it after the mint is initialized.

### Generation 2 — new confidential mint

Confidential transfers cannot be retrofitted to an initialized mint. I create a new mint address, carry forward the Generation 1 extensions, and add:

- `PermanentDelegate` for issuer enforcement against public token balances.
- `ConfidentialTransferMint` with `auto_approve_new_accounts = false`, so account opt-in requires issuer approval.
- `ConfidentialTransferFeeConfig`, which is required when transfer fees and confidential transfers coexist.

The new mint's `MetadataPointer` points to the new mint, not the retired mint. The account allocation includes `TransferFeeAmount`, `ConfidentialTransferAccount`, and `ConfidentialTransferFeeAmount` as needed.

## Project structure

```text
.
├── Anchor.toml
├── Cargo.toml
├── rust-toolchain.toml
├── programs/
│   └── token-22-ct/
│       ├── Cargo.toml
│       ├── src/
│       │   ├── lib.rs
│       │   ├── constants.rs
│       │   ├── error.rs
│       │   ├── helpers/
│       │   │   ├── fees.rs
│       │   │   └── mint_init.rs
│       │   └── instructions/
│       │       ├── remittance/
│       │       └── confidential/
│       └── tests/
│           ├── common/mod.rs
│           ├── mint.rs
│           ├── authority.rs
│           └── confidential.rs
├── docs/
│   ├── architecture.png
│   ├── confidential-lifecycle.md
│   └── seizure-vs-confidentiality.md
└── scripts/
    ├── fetch-token-2022-test-program.sh
    ├── test.sh
    └── format.sh
```

## How I run it

I use the toolchain pinned in `rust-toolchain.toml` and install the matching Solana/Anchor build tools first. From the repository root:

```bash
./scripts/format.sh
./scripts/test.sh
```

The test script fetches a pinned Token-2022 test runtime, verifies its Git blob hash, builds my Anchor SBF program, and runs the LiteSVM integration tests. The confidential tests need the Token-2022 runtime with `zk-ops`; LiteSVM's default Token-2022 builtin is not sufficient.

I can also run the commands manually:

```bash
./scripts/fetch-token-2022-test-program.sh
anchor build
TOKEN_2022_PROGRAM_SO="$PWD/programs/token-22-ct/tests/fixtures/spl_token_2022.so" \
TOKEN_22_CT_PROGRAM_SO="$PWD/target/deploy/token_22_ct.so" \
cargo test -p token-22-ct -- --nocapture
```

## Integration-test coverage

The current test suite has nine integration tests across three files. See [`docs/validation.md`](docs/validation.md) for the checks already run and the build/test checks that still need to be executed with the Rust/Solana toolchain. The tests cover success paths and adversarial/invalid paths. When a transaction is expected to fail, the harness checks the exact instruction error and verifies that watched accounts are byte-for-byte unchanged.

| Test | What I verify |
|---|---|
| `remittance_mint_has_the_exact_v1_extension_set_and_metadata` | Fixed extensions, self-pointer, variable-length metadata, account sizing, default frozen state, allowlist |
| `confidential_mint_is_a_new_mint_with_manual_approval_and_confidential_fees` | Replacement mint extension set, manual approval, confidential fee config, no late retrofit |
| `mint_close_authority_can_close_only_after_supply_reaches_zero` | Mint cannot close with outstanding supply; rent returns after burn-to-zero |
| `kyc_thaws_only_the_selected_account_and_default_state_only_affects_new_accounts` | Individual KYC thaw is separate from the default state for future accounts |
| `fee_checked_transfers_use_the_active_epoch_schedule_and_collect_issuer_revenue` | Fee rounding, cap, epoch schedule change, fee harvesting and issuer collection |
| `permanent_delegate_can_seize_public_balance_but_not_without_its_authority` | Correct delegate can move public funds; an impostor cannot |
| `configure_is_owner_only_manual_approval_and_kyc_are_independent` | Relayer ATA creation, owner-only reallocation/configuration, issuer approval, independent KYC thaw |
| `two_users_complete_confidential_transfer_with_fee_apply_and_withdraw` | Proof-backed transfer-with-fee, encrypted fee, sender/recipient pending-balance application, withdrawals and supply conservation |
| `permanent_delegate_cannot_seize_encrypted_confidential_balance_freeze_only_contains` | PermanentDelegate cannot reach encrypted balance; freeze immobilizes rather than redirects |

## Important privacy and enforcement boundary

My design supports confidential transfer amounts and public-balance seizure, but it does **not** give the issuer unilateral seizure of encrypted confidential balances. `PermanentDelegate` operates on the public token balance. The freeze authority can immobilize an account, not redirect its confidential funds. An auditor ElGamal key can decrypt amounts encrypted for that auditor; it does not grant token-account signing or seizure authority.

Also, confidential transfers do not hide addresses, ownership, transaction timing, public deposits, or public withdrawals. I document the exact boundary in [`docs/seizure-vs-confidentiality.md`](docs/seizure-vs-confidentiality.md).

## Migration and safety

Generation 2 is a new mint; creating it does not migrate Generation 1 holders automatically. Before using real funds, I need a reviewed redemption/cutover plan, reserve and supply accounting, holder communications, fee treatment, authority governance, and operational procedures for KYC and sanctions.

This is a learning and engineering project, not an audited stablecoin. I do not deploy real funds until the full build, tests, authority review, validator compatibility checks, and independent security review are complete.

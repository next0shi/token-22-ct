# Confidential transfer lifecycle

This is the working map for the confidential instructions in `src/instructions/confidential/` and the integration flow in `tests/confidential.rs`.

## Account onboarding and who signs

| Step | Who performs it | Authority rule |
|---|---|---|
| Create the ATA | Payer/relayer | The payer can create the associated token account; the owner does not need to sign ATA creation |
| Reallocate confidential extensions | Token-account owner | Owner authorizes the extension reallocation |
| ConfigureAccount | Token-account owner | Owner signs and supplies the ElGamal key plus a verified `PubkeyValidity` proof context |
| ApproveAccount | Issuer/confidential authority | Required because the mint has `auto_approve_new_accounts = false` |
| Thaw after KYC | Freeze authority | Thaws this individual account only |

Creating an ATA does not configure confidential transfers. A relayer must never substitute their own ElGamal/AES keys for the holder's keys.

## Required order

```text
1. Relayer creates ATA (new account inherits Frozen default)
2. Owner reallocates ConfidentialTransferAccount + ConfidentialTransferFeeAmount
3. Owner ConfigureAccount + PubkeyValidity proof context
4. Issuer ApproveAccount (manual approval)
5. Freeze authority ThawAccount after KYC clears
6. Owner DepositConfidentialTokens (public amount -> encrypted pending balance)
7. Owner ApplyPendingBalance (pending -> available encrypted balance)
8. Owner confidential TransferWithFee (five verified proof contexts)
9. Recipient ApplyPendingBalance
10. Sender ApplyPendingBalance before withdrawal
11. Owner WithdrawConfidentialTokens (encrypted available -> public balance)
```

`DefaultAccountState` sets the initial state of newly created token accounts. `ThawAccount` changes one existing account. Changing the mint default does not thaw existing accounts.

## Confidential transfer proof contexts

The on-chain program accepts proof context accounts that have already been verified by the ZK ElGamal Proof Program. The holder's client generates proof data using the holder's secret key material, submits it to the proof program, and passes the verified context accounts to my Anchor instruction.

For the fee-bearing confidential transfer, the proof accounts are passed in this order:

1. Ciphertext commitment equality.
2. Transfer-amount ciphertext validity.
3. Percentage-with-cap fee proof.
4. Fee-ciphertext validity.
5. Range proof.

The instruction rejects a missing proof context and tests reject reordered proof contexts. My on-chain program does not receive the holder's ElGamal or AES secret keys and cannot generate those proofs itself.

## Visibility

| Data | Visibility |
|---|---|
| Mint address, token account address, owner, transaction timing | Public |
| Public token balances and public checked transfer amounts | Public |
| Deposit amount and withdrawal amount | Public |
| Confidential pending and available balances | Encrypted |
| Confidential transfer amount | Encrypted in ciphertexts and supported by proofs |
| Confidential withheld fee | Encrypted in `ConfidentialTransferFeeAmount` |
| Amounts encrypted for the auditor key | Decryptable by the configured auditor key |

Confidential transfers do not conceal addresses, ownership, transaction timing, public deposits, or public withdrawals.

## Pending-balance rules

A deposit or incoming confidential transfer credits the pending balance. The owner must call `ApplyPendingBalance` before those credits can be spent or withdrawn. The expected credit counter protects against applying a stale state.

My withdrawal instruction also checks that both pending ciphertext halves are zero. If pending credits remain, it returns `PendingBalanceNotApplied` instead of allowing the holder to submit a withdrawal based on stale available-balance state. The end-to-end test applies the recipient's pending balance and explicitly applies the sender's balance before withdrawal.

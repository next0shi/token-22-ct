# Seizure authority and confidential balances

My Generation 2 mint combines `PermanentDelegate` with confidential transfers, but those features do not give the issuer the same control over every balance representation.

## What I can enforce

`PermanentDelegate` is checked by my `seize` instruction and then used as the authority for a Token-2022 `transfer_checked_with_fee` CPI. It can move a holder's **public token balance** to a destination without the holder signing. The normal `TransferFeeConfig` still applies, so the destination receives the net amount and the fee is withheld.

The confidential lifecycle separately moves public tokens into encrypted pending and available balances, and transfers confidential value using the fee-bearing ZK proof path.

## What I cannot claim

Once tokens are deposited and applied into an encrypted confidential balance, a normal public transfer has no public amount to debit. `PermanentDelegate` does not give the issuer the holder's ElGamal secret key, cannot decrypt the holder's encrypted available balance, and cannot create the holder's confidential-transfer proofs.

The auditor ElGamal key only provides visibility into amounts encrypted for that key. It is not a token-account signing key and does not grant spending or seizure authority.

The freeze authority can freeze the account. That immobilizes transfers and withdrawals, including the holder's own withdrawal, but it does not redirect the encrypted balance to the issuer.

## Operational decision

I must not represent this design as providing unilateral seizure of confidential balances. If a legal requirement demands that exact power, the product policy and token model need a separately reviewed enforcement rule. Possible policy questions include whether sanctioned accounts can opt into confidential transfers, whether enforcement can require a public balance, and how a holder who refuses to cooperate is handled. A holder-controlled withdrawal is not a coercive seizure mechanism.

The test `permanent_delegate_cannot_seize_encrypted_confidential_balance_freeze_only_contains` records this boundary as an executable integration scenario.

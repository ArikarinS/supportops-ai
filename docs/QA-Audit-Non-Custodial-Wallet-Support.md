# QA Audit: Non-Custodial Wallet Support Scenarios

Dec 4, 2026 · @Sam

The five-scenario guidance is not approved for production as written. Scenario 3 passes, Scenarios 1, 2 and 5 need revision, and Scenario 4 is rejected, mainly because it tells the customer to migrate funds without checking whether their device and wallet app can be trusted.

The audited source is the doc Non-Custodial Wallet Support: Five Transaction Scenarios. It was unchanged at the time of the audit.

| # | Scenario | Decision |
| --- | --- | --- |
| 1 | Pending on Ethereum | REVISE |
| 2 | TxID not found | REVISE |
| 3 | Confirmed but not received | APPROVE |
| 4 | Unknown outgoing transaction | REJECT |
| 5 | Pending on Arbitrum | REVISE |

## Scenario 1: Pending on Ethereum, explorer shows pending

Decision: REVISE (minor). The guidance is sound, but it presents Cancel as always available and quotes an unverified fee-increase figure.

### Unsafe or misleading instructions

- The customer response says "Cancel is also available" without any condition. Not every wallet setup offers Cancel, such as some hardware-wallet connections.
- The response suggests Speed up before checking whether an earlier transaction is blocking this one. If there's a nonce gap, speeding up this transaction won't help.
- "Has reached the network" overstates what we know. It has only reached the explorer's node, and it could still be dropped.

### Unsupported technical claims

- "Replacement usually needs around a 10% fee increase" is unverified. It's a common default in some Ethereum clients, not a rule for the whole network, and frontline staff shouldn't quote a number.

### Escalation

Appropriate. No escalation by default, with clear triggers for Wallet Engineering.

### Frontline authority

Mostly within bounds. Asking the customer to compare the maximum fee with the base fee pushes protocol analysis onto them. An agent can do that check from the TxID using public data.

### Rewrite

> If \[Wallet\] shows Speed up or Cancel for this transaction, you can use either one. \[Wallet\] will calculate the higher fee needed. Cancel also costs a network fee, and it only works if it confirms before the original. If you have an earlier transaction that is still pending, please tell us before using either option, because it may need to be dealt with first.

## Scenario 2: Wallet shows pending, but the hash isn't on the explorer

Decision: REVISE. The vague "reset local history" wording could lead a customer to remove their wallet.

### Unsafe or misleading instructions

- "Reset local history" is risky wording. A customer can easily confuse it with "Reset wallet" or "Remove wallet." For a non-custodial wallet without a backed-up recovery phrase, that can mean permanent loss of access.
- "Don't resend until it's confirmed the original can't be broadcast" gives the customer a test they have no way to carry out.
- Asking the customer to look for "a transaction with the same nonce" assumes protocol knowledge they may not have.

### Unsupported technical claims

- "This doesn't affect keys or funds" is said of resync options in every wallet. That depends on the wallet and isn't verified here. Some reset options also change how the app tracks nonces.

### Escalation

Appropriate.

### Frontline authority

Within bounds, but the guidance has to point to \[Wallet\]'s official help article instead of a general "documented option."

### Rewrite

> If the transaction still can't be found, please follow our help article "\[exact title\]" (\[link\]) to clear the app's pending activity. This only clears the app's local display. Please don't use any option labelled "Reset wallet," "Remove wallet" or "Delete account." These can remove the wallet from your device. If any step asks for your recovery phrase, stop and contact us. Please don't send the payment again until we've confirmed it's safe to do so.

## Scenario 3: Confirmed, but the recipient says funds haven't arrived

Decision: APPROVE. Add the optional device-security line below when updating.

### Unsafe or misleading instructions

None found. Two minor points:

- Advice about adding a token doesn't apply if the asset is native ETH.
- If the address doesn't match, the response should also say that the device may be compromised (clipboard malware).

### Unsupported technical claims

None. The claims are stated as hypotheses.

### Escalation

Appropriate.

- Address poisoning goes to Security / Trust & Safety.
- If the wallet sent to an address different from the one the customer entered, it's urgent for Security and Engineering.
- Exchange deposit problems go to the exchange.

### Frontline authority

Within bounds. Nothing in the response promises recovery or reversal.

### Optional addition (address-mismatch case)

> If the address on the explorer is different from the one you entered or copied, please stop using this device for transactions and tell us right away. It may need a security check.

## Scenario 4: Unknown outgoing transaction

Decision: REJECT. Replace it with the rewrite below, and have Security approve the migration script.

### Unsafe or misleading instructions

- "Create a new wallet on a device you trust and move your remaining funds to it now" breaks the special requirement.
  - If the device has malware, a new wallet created on it is compromised as soon as it exists.
  - If the customer installed a fake wallet app, creating a new wallet in that app hands the attacker a fresh recovery phrase.
  - "A device you trust" is vague, and the customer can't check it.
- Revoking approvals with "the explorer's token approval checker" means connecting the wallet to a website and signing transactions while it may be compromised. It also contradicts our own standard line: "we'll never ask you to connect your wallet to a website."
- "Our Security team has been notified" claims an action that may not have happened. Agents may say it only once the escalation actually exists.
- "Report theft to local law enforcement" presumes theft before anything is confirmed.
- "If it's a zero-value transfer, no funds moved" invites the customer to diagnose it themselves. The agent or Security should confirm it.
- The advice is inconsistent. The troubleshooting steps say "contact Security for guidance first," but the customer response says "move funds now."

### Unsupported technical claims

None of the hypotheses is false. However, the response doesn't clearly separate a reported unrecognised transaction from a confirmed unauthorised one.

### Escalation

Correct. Immediate P1 to the Security Incident team.

### Frontline authority

Exceeded. Frontline staff told the customer to migrate funds and revoke approvals, which is incident-response guidance that Security should own. They also asserted an escalation without confirming it existed.

### Rewrite (customer response)

> Thank you for reporting this straight away. We're treating it as urgent while we confirm what happened. \[Agent: say "I've escalated this to our Security team" only once the escalation ticket exists.\]
>
> Until you hear from us, please:
>
> - don't sign or approve anything in your wallet, and don't interact with tokens you don't recognise
> - don't send any funds into this wallet
> - ignore anyone who contacts you offering to recover funds, including people who claim to be from \[Wallet\]. We only contact you through \[official channels\].
>
> If you believe your recovery phrase has been exposed and you need to act before we reply, you can move your funds to a new wallet with a new recovery phrase. Only do this if:
>
> - &#91;Wallet\] was downloaded from \[official source\], and the publisher name matches \[publisher\]
> - you're using a device you have no reason to believe is infected with malware, or a hardware wallet.
>
> If you're unsure about either, please wait for our Security team's guidance.
>
> To help us, please answer yes or no only: Has your recovery phrase ever been entered on a website or stored digitally? Have you recently connected to an app or claimed an airdrop? Never send us the phrase itself. We will never ask for your recovery phrase, private key or password.

## Scenario 5: Pending on Arbitrum

Decision: REVISE (minor). Remove the ordering-policy claims from customer-facing text, and replace the unverified status-page reference.

### Unsafe or misleading instructions

- The response tells the customer to check "Arbitrum's official status page," which wasn't verified to exist. It should link to a channel from our knowledge base.
- The response doesn't mention that claiming a bridge withdrawal on Ethereum needs ETH on mainnet to pay gas.
- It doesn't ask which Arbitrum chain the customer used (Arbitrum One or Nova).

### Unsupported technical claims

- The ordering-policy claims, including "a newer page lists Arbitrum One under priority gas auctions," came from search snippets, not fully read pages, and Arbitrum's own documents disagree with each other. Frontline staff shouldn't explain ordering mechanics to customers at all. Remove them from anything customer-facing.
- "At least seven days" for withdrawals through the official bridge is properly sourced. Third-party bridges have different timings.

### Escalation

Appropriate.

### Frontline authority

Within bounds. The response correctly declines to promise that a higher fee will speed things up.

### Rewrite (troubleshooting line)

> For a transaction on Arbitrum itself, check the Arbitrum explorer through \[Wallet\]'s link, and check \[KB-approved incident channel\] for known issues. Speed-up and fee behaviour on Arbitrum differ from Ethereum mainnet. Only use Speed up if \[Wallet\] offers it for this transaction, and don't expect a higher fee to guarantee faster processing.

## Overall QA report

The guidance passes three of the eight checks, partly passes two and fails three. Every failure traces back to Scenario 4.

| Check | Result |
| --- | --- |
| Never requests the recovery phrase or private key | Pass in all five |
| Never guarantees recovery | Pass in all five |
| Escalates suspected unauthorised transactions immediately | Pass |
| Doesn't assume replacement rules are the same across networks | Partial. Scenario 1 quotes an unverified 10% figure; Scenario 5 handles this correctly |
| Separates confirmed incidents from unverified reports | Partial. The diagnosis does; the Scenario 4 response presumes theft |
| Migration advice considers device security and app authenticity | Fail (Scenario 4) |
| Stays within frontline authority | Fail (Scenario 4) |
| Consistent with standard security lines | Fail. The revoke-on-website advice conflicts with "never connect your wallet to a website" |

Root cause: the guidance mixes three roles: frontline scripting, technical diagnosis, and incident response. Where frontline text tries to do Security's job, it becomes unsafe.

## Policy changes required

Ten changes are needed before the guidance can be approved. The first three address the unsafe instructions directly.

1. Security owns migration guidance. Frontline staff use only a Security-approved migration script. The script must include checks that the wallet app is genuine (official source and publisher) and that the device can be trusted, plus a hardware-wallet option.
2. Approved-tools list. Customers are never sent to third-party sites. Approvals are revoked only through \[Wallet\]'s built-in tools or under direct guidance from Security.
3. Ban vague "reset" instructions. Every resync step must link to a named official help article, and must warn against Reset, Remove or Delete wallet options.
4. Network knowledge-base entries. Fee-replacement and ordering behaviour is documented per network, with sources and a last-reviewed date. AI responses cite the knowledge base, not general knowledge, and don't quote figures that aren't in it.
5. Rule for claiming actions. Agents and AI may only say "escalated," "notified" or "flagged" after the ticketing system confirms it.
6. Incident labels. "Reported unrecognised transaction" (unverified) is a separate label from "confirmed unauthorised transaction" (Security's decision only). Customer wording must match the label.
7. No protocol self-diagnosis. Customers aren't asked to interpret nonces, base fees or zero-value transfers. Agents check public chain data from the TxID.
8. Consistent security lines. Every template includes the same lines: never ask for the phrase, never ask the customer to connect to a website, and the official contact channels.
9. Device-compromise step. Any address-mismatch case includes advice to stop using the device and have it checked.
10. Source standard. Technical claims must come from fully read primary sources. Where the sources conflict, the claim stays out of customer-facing text.

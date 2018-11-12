# Index of Accepted Proposals

* to-remote to use static address (Rusty)
* Add symmetric CSV delay commitment outputs (Rusty)
* Add 2-byte error codes (roasbeef)
* Should ping before sending commitment signed (Fabrice? cdecker?)
* Define inline BIP69 (Matt)
* Splicing w/ renegotiated channel params! (Rusty)
    * Splice out w/ upfront shutdown script (Rusty)
* Wumbo bit for large channels (roasbeef)
* Dual funded channels, maker advertisement (cdecker, niftynei)
* RBF for funding txns, continue on ML (conner)
* 2p-ecdsa for private channel funding, global+local feature bits (conner)
* Extra Onion Blob decoding (Rusty)
* Base+OG AMP (conner)
* Document non-strict forwarding (conner)
* Rendezvous routing proposal (cdecker, CJP)
* Protocol-level ACK/soft errors (roasbeef)
* DNS queries + global list (cdecker)
* New scid format (Pierre)
* INV gossip (roasbeef)
* Set-reconciliation gossip (Matt)
* Maximum CLTV of 2016 (joost or Rusty)
* Chain hashes in Init message (Rusty)
* Schnorr gossip messages (conner)
* Separate port for gossip/ephemeral gossip pubkey (conner)
* Channel range queries w/ timestamps (Pierre)
* Channel_announcement + channel_close w/ merkle proofs (cdecker)
* Block header forwarding (in ping?) (cdecker? conner?)
* channel_update really_really_really_disable bit 2 (Matt)

# Accepted Proposal List

The attendees edited a [Google Doc](https://docs.google.com/document/d/1ZgAfJsMsvrhCoc_masdmuH4gJ1R03_6EYF4UmsHxny4/edit#), which became a rough agenda in which the decisions were noted.  These have been preserved below:

## Simple Protocol Modifications (5)
* Nodes SHOULD NOT offer less than 2000 satoshis for a channel.
* Nodes SHOULD NOT offer to_self_delay > 2016.
* SHOULD NOT offer minimum_depth > 10
    * Reason: Recognizes existing limits
* Nodes SHOULD offer dust_limit_satoshis of 546
    * Reason: Simplicity?
* Nodes MUST set max_accepted_htlcs to 483.
    * Reason: there's no reason not to accept (then fail) htlcs.
* to_remote output key is static, not rotated:
    * This removes requirement for option_data_loss_protect my_current_per_commitment_point field
* Add delay to both sides of a unilateral close
    * Symmetry removes game theory where I try to get *you* to close and vice-versa.

## Probing and Errors

* New return message of same format as error (ie. must be tied to an HTLC)
    * Soft error: “HTLC STUCK MORE THAN 30? SECONDS” (intermediate node)
    * “HTLC PARTIAL RECEIVED” (final recipient) for AMP.
    * Add node_announcement (ie. global) feature bit and define soft error message format

* Proper error codes (roasbeef)
    * DECISION: add 2 byte code (append for backwards compat)
    * (DECISION: defer programmatic payload)

* Switch to encrypt-then-mac, using mac-then-encrypt atm (for final error payload)
    * DECISION: document why, or fix it.

* Nodes SHOULD ping ahead of commitment_signed if no recently received traffic
    * Should prevent many stuck HTLCs.
* Nodes SHOULD randomly probe network with circular payments (or maybe fake payment_hash)
    * Triggers detection of dead channels.

## TX And Fees

* Remove BIP69 reference, incorporate exact specification into BOLT#3.
* Use CPFP and P2WSH(OP_TRUE) output (roasbeef)
    * RBF is impossible for uncooperative close, and CPFP doesn't work with CSV delayed outputs, and guessing what future fees will be at commitment time is impossible.     
    * sighash single+anyonecanpay on 2nd level txes to allow batching and fee increase [joost]
    * Long discussion: RBF rules and package size rules for bitcoind's mempool make avoiding the possibility of blocking with low-fee giant tx difficult.  But outputs should be spent-by-anyone to avoid UTXO bloat.
    * DECISION: Feerate 253 sat/kSipa. One 1000-satoshi "pushme" output for each to_local/remote (ie. iff they exist).  Script uses same pubkey as to_local/remote, OR 100-CSV delay (once in chain, turns into anyone can spend once they see the to_local/remote spend).
    * DECISION: commitment_tx fees are always paid by open_channel sender (initiator).
    * DECISION: requires slight bitcoind exception to exceed package size as special case to avoid corner case DoS possibility.

## Funding and Splicing

* Reanchoring/Splicing (Rusty)
    * https://lists.linuxfoundation.org/pipermail/lightning-dev/2018-October/001434.html (Note that this requires enhancement for P2SH, a-la Roasbeef)
    * Renegotiation other parameters.
    * Only allow splice out to shutdown_scriptpubkey if negotiated.
    * Fees on splicing tx are paid proportional to the weight of inputs/outputs each side proposes for that splice operation.
    * TODO: Decide how to RBF this?

* Dual Funded channels
    * Needs exact details for how each side specifies what utxos to use (backwards compat!).
    * Funding tx fees are always paid by open_channel sender (initiator).
    * Closing negotiation goes as current, but starting with >= current commitment_tx fee + push-button outputs as lowest possible fee amount.

* Advertisement of offer to dual funding, as per https://lists.linuxfoundation.org/pipermail/lightning-dev/2018-November/001532.html 

* Define global feature bit for using 2of2 for *private* channels
    * If both sides offer, and do not both say they want channel public, use this construction
    * Avoids problem that gossip channel_announce assumes current construction.
    * Conner to write up details.

## Routing and Onions
* realm byte becomes 'type' byte.
    * Instead of defining what chain to use, top bit means "next 32 bytes are the chainid".
    * Lower 4 bits are how many hops_data to consume (minus one) -> [1 - 17] hops.
    * To be bikeshedded on-list:
        * Do we use zero next addr and consume the hmac? 
        * Do we have two signalling types, the intermediate and the exit hop? 
        * Can the signalling hop also allow you to consume data? (the 12 bytes)

* "Base AMP" is to be implemented with an onion flag to tell final node to wait for more payment.
    * This could be a flag in the BOLT11 invoice, or global feature.
    * This provides Proof-of-Payment, but no decorrelation between paths.
* "Original AMP" is also to be implemented, similarly needs bolt11 flag or global feature.
    * Provides decorrelation between paths, but no Proof-of-Payment.
    * Spontaneous payment as subset of OG AMP.

* document that scid is not binding, allow extra channel_updates in errors for “upselling”.

* Rendez-vous routing (CJP, cdecker):
    * New global "I understand rendevous" feature bit.
    * Include the ephemeral key switch at the rendez-vous point: Only requires a global feature bit to signal ephkey switching support and the multi per-hop payloads to include the ephkey at that hop (cdecker)
    * Recommend nodes creating payments sometimes use this spontaneously.
    * DECISION: Ack pending analysis, needs new bolt11 field.
    * [Design document](https://github.com/lightningnetwork/lightning-rfc/wiki/Rendez-vous-mechanism-on-top-of-Sphinx)

* DNS seeds (cdecker)
    DECISION: needs proposal for filter by global feature bits / tor address?
    DECISION: better care and feeding of DNS seeds, and set up global list.

## Gossip Changes

* Short-channel-ids should be formatted as 2223x4456x1: decimal, x-separated

* INV (inventory) based gossip (roasbeef)
* ann tuples:
    * Chan update: (chanID, updateTime, flags)
    * Node ann: (nodeID, updateTime) <- use chanID/direction instead of nodeid.
    * Chan ann: (chanID, updateTime)
    * DECISION: Ack, need detailed proposal.
    * DECISION: MC to propose set reconciliation.

* Extend `init` to have `num_chain_hash` and `chain_hash` fields.
    * Helps you tell if you are interested in any chains peer is.

* Moving to Schnorr signatures on announcements/updates (conner)
    * DECISION: Use Schnorr-BIP.  New channel_announce2(?)  Debate removal of chain_id for bitcoin mainnet.  New local bit.  Create proposal on-list.
    * Consider channel_update2 maybe to also remove chain_id?

* Updating channel range queries to include timestamps (Fabrice)
See https://lists.linuxfoundation.org/pipermail/lightning-dev/2018-October/001426.html and https://github.com/lightningnetwork/lightning-rfc/issues/480 
    * DECISION: Accept, local feature, new message types

* Forwarding Bitcoin data over the overlay (cdecker)
    * channel_announcement proofs
        * channel_announcement_plus_proof (channel_announce + tx + merkle)
    * channel_close proof
        * A new msg with tx and proof.
        * DECISION: Bikeshed on list?
    * Bitcoin block header forwarding
        * 80 bytes every 10 minutes
        * DECISION: Bikeshed on list?

* channel_update permanently-close bit (BlueMatt)
    * really_really_really_disable (bit 2).
    * DECISION: yes (and also set disable bit for backwards compat).

# Deferred Decisions

* RBF for funding transactions? (Conner)                        
  * Can add/remove new inputs (ie both sides double-spend at least one input)? Or only pull from existing inputs?
  * New message type.

* Actually need maps for optional fields to work properly? (Connor)
    * TLV? (type, length, value) 
    * Top-level keys should be unique
    * Can add arrays/dictionaries as subtype
    * DECISION: Agreement, but we don’t have an immediate need (wait until we do).

* Elimination subsatoshi amounts as an option (Gert-Jaap)
    * Just set min_htlc amount, and add 999 msat to base fee.
    * DECISION: defer

* Reliable/provable error return chain-of-custody (roasbeef)
    * Attributable errors 
    * Sign with signature as well 
    * Able to then use to prove failures  
    DECISION: Rusty to write up scheme, rewrite several times, if sane, post. DEFER

*  DoS Avoidance by Onion Unwrapping (Rusty)
    * https://lists.linuxfoundation.org/pipermail/lightning-dev/2015-August/000135.html
    * Modification required: when you hand back the unilateral close tx, you have to also provide a merkle tree for unconfirmed (and maybe dust) HTLCs, implying some limit on number of such HTLCs you can have at once.
    * DECISION: defer, come up w/ detailed proposal.

* Increasing maxchannel capacity:
    * Define WUMBO bit.
    * "Wumbology" is the study of wumbo and anything that is or of a wumbo nature
    * Applies iff both sides flag it. SHOULD be explicitly requested by user.  Defer?

* Link-level payment splitting (roasbeef):
    * an htlc came on an incoming chan, to the next hop i have 4 chans, neither of these chans themselves can carry the htlc, this would let me split the htlc at the link level and send 3 htlcs
    * Fee schedule: use one fee/timelock policy for all channels between two nodes? Simplifies routing/gossip, decreases failure rates (between multi-channel peers) since intermediaries can use local knowledge of channel balance to split payment (conner)
    * DECISION: proposal on list, bikeshed there.

* “Local routes” for advertising private channels (Rusty)
    * Provides payment deniability to nodes with only private channels, because they *may* forward.
    * https://lists.linuxfoundation.org/pipermail/lightning-dev/2018-November/001486.html 

* HORNET (roasbeef)
    * DECISION: defer

* Commit to version properly in onion payload (roasbeef)
    * DECISION: fix this when we introduce non-0 version!

* Key rotation onion blob (roasbeef)
    * DECISION: discuss on-list, what messaging, what timing.

* “Backbone” channels for fast routing sync? (Rusty)
    * A roughly agreed (rotating) subset of channels which get send in gossip sync first
    * DECISION: defer, needs proposal on list.

* fee functions (conner)
    * Should time lock also become a factor in the fee function? The sender tries to weigh in time lock during path finding, but for intermediaries there is no extra fee for long time locks. [joost]
    * DECISION: defer needs more research 

* Standard format for LApps to get an invoice from LN wallet (Takaya Imai)
    * "lightning:" format is recommended in BOLT #11 when requesting lightning payment from LApps to LN wallet. I think that opposite way is also needed, that is, a case that LApps want to send lightning payment to LN wallet seamlessly.
    * Spontaneous and recurring/streamed payments (shachain, or similar) (Rusty)
    * Continuous Payment Chunk (like coupon tickets) (Takaya Imai)
    * LApps like pay-per-click needs to issue many invoices for api provider to receive lightning pay. It is possible to implement on application side but overhead for payment process is very large. "Streaming Payments" is a solution for it. Payment amount is changeable for one invoice (one preimage hash) by delaying to send preimage but receiving lightning pay by "Streaming Payments" is not continuous but just last and it needs user permission to pay for each amount changes. "Continuous Payments Chunk" is a way to receive many lightning payments by just one invoice. This way is to make one invoice include several preimage hashes such as 100 hashes and limit payment amount for one preimage hash in advance in order to make seamless lightning payments with just the first user permission securely.
        * Easier post-Schnorr (Rusty)
    * Actual “Proof that I paid” instead of “proof that someone paid”. Maybe it can only be done interactively (payer passes pubkey to payee, payee includes pubkey in invoice) ? (CJP)
        * Payee sends encrypted 32 bytes to payer.  Encryption key for this data is payment preimage.  Payer can show decrypted form of 32 bytes to prove that it received the payment preimage, and if payee->payer channel is secure, only the payer could have gotten the encrypted 32 bytes.  When decrypted form is presented by the payer, it shows (1) the payer paid (since they could decrypt it) and (2) the payer is the one that was given the encrypted 32 bytes in the first place.  If the product being sold is a digital good, it could be an activation key or decryption key for the digital good, without requiring an external court system to enforce the exchange. (ZmnSCPxj)
        * Easier post-Schnorr (Rusty)
    * Updateable / revokeable proofs of payment (e.g. for refunds). Updates will of course require signatures from affected parties, and if applicable the preimage of an update payment. (CJP)
        * https://lists.linuxfoundation.org/pipermail/lightning-dev/2018-November/001504.html
    * DECISION: Defer on-list discussion...

* Decorrelation (ajtowns)
    * DECISION: start work but no time pressure, at least before 1.2/2.0

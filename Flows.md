# Transaction Reception

## P2P Transaction Reception

- [External] Sends serialized TX in MessagePack to the P2P interface.
- [P2PService(N)/run] Sends event to `handle_behaviour_event`.
- [P2PService(N)/handle_behaviour_event] Filters the event.
- [P2PService(N)/handle_behaviour_event] Deserializes the payload from MessagePack.
- [P2PService(N)/handle_behaviour_event] Sends the payload to `handle_gossip_msg`.
- [P2PService(N)/handle_gossip_msg] Checks the transaction network.
- [P2PService(N)/submit_tx_internal] Checks if the transaction is already in the database with a request to the DB service (Req::HasTx(tx)).
- [DbService(N)/handle_requests] Checks the DB and responds.
- [P2PService(N)/submit_tx_internal] Sends the transaction, attachments, and size to the TransactionService (CoreMsg::AddTx((tx, size, attachments))).
- [TransactionService(C)/handle_messages] Verifies the transaction.
- [TransactionService(C)/handle_messages] Inserts into the pool.
- [TransactionService(C)/handle_messages] If not present, adds to `old_collector`.
- [TransactionService(C)/handle_messages] If not present, `check_whether_to_build_block` <- Follow a separate flow.

## REST Transaction Reception

- [External] Sends serialized TX in MessagePack to the POST "/submit_tx" endpoint.
- [rest_api(N)/submit_tx] Checks the size of the transaction.
- [rest_api(N)/submit_tx] Deserializes the transaction.
- [rest_api(N)/submit_tx] Sends to `submit_tx_internal`.
- [rest_api(N)/submit_tx_internal] Checks the network.
- [rest_api(N)/submit_tx_internal] Checks if the transaction is already in the database with a request to the DB service (Req::HasTx(tx)).
- [DbService(N)/handle_requests] Checks the DB and responds.
- [rest_api(N)/submit_tx_internal] Propagates the transaction to the P2PService (Msg::PropagateTxToPeers).
- [P2PService(N)/handle_messages] Via behavior, publishes the serialized transaction on the gossip layer `self.swarm.behaviour_mut().gossipsub.publish(topic, tx)` on the topic `TrinciTopics::Txs`.
- [rest_api(N)/submit_tx_internal] Sends the transaction, attachments, and size to the TransactionService (CoreMsg::AddTx((tx, size, attachments))).
- [TransactionService(C)/handle_messages] Verifies the transaction.
- [TransactionService(C)/handle_messages] Inserts into the pool.
- [TransactionService(C)/handle_messages] If not present, adds to `old_collector`.
- [TransactionService(C)/handle_messages] If not present, `check_whether_to_build_block` <- Follow a separate flow.

# Block Reception

- [External] Sends serialized block in MessagePack to the P2P interface.
- [P2PService(N)/run] Sends event to `handle_behaviour_event`.
- [P2PService(N)/handle_behaviour_event] Filters the event.
- [P2PService(N)/handle_behaviour_event] Deserializes the payload from MessagePack.
- [P2PService(N)/handle_behaviour_event] Sends the payload to `handle_gossip_msg`.
- [P2PService(N)/handle_behaviour_event] Sends the block to the ConsensusService (BlockFromPeer(block, confirmation, txs_hashes)).
- [ConsensusService(C)/handle_messages] Checks if the node is in consolidation.
- If in consolidation for the block height received:
    - [ConsensusService(C)/handle_messages] If in consolidation, discards the block.
- If not in consolidation for the block height received:
    - [ConsensusService(C)/handle_messages] Verifies the block.
    - [ConsensusService(C)/handle_messages] Checks that the round of the block is >= to the node's current round.
    - [ConsensusService(C)/handle_messages] Checks that the block height is > the node's local height.
    - [ConsensusService(C)/handle_messages] Inserts the block into the entry for the block's height in the `block_collector`.
    - [ConsensusService(C)/handle_messages] Sends block confirmations to `update_proposals`.
    - [ConsensusService(C)/update_proposals] Retrieves proposals for the block height.
    - If the collection exists:
        - [ConsensusService(C)/update_proposals] Increases the number of confirmations for the proposed block or creates a set if it doesn't exist.
    - If the collection doesn't exist:
        - [ConsensusService(C)/update_proposals] Creates the collection and inserts the received confirmations.
    - [ConsensusService(C)/handle_messages] In case of a single player, checks `verify_block_proposal_quorum` <- Follow a separate flow.
    - [ConsensusService(C)/handle_messages] Sends the block to the CoreInterface/NodeInterface via Msg::PropagateBlockToPeers(block, confirmation, txs_hashes).
    - [CoreInterface|NodeInterface(N)/handle_messages] Emits event?
    - [CoreInterface|NodeInterface(N)/handle_messages] Sends the block to peers via Msg::PropagateBlockToPeers.
    - [P2PService(N)/handle_int_comm] Filters the message.
    - [P2PService(N)/handle_messages] Filters the message.
    - [P2PService(N)/handle_messages] Via behavior, publishes the serialized block on the gossip layer `self.swarm.behaviour_mut().gossipsub.publish(topic, tx)` on the topic `TrinciTopics::Blocks`.

# Confirmation Reception

- [External] Sends serialized block in MessagePack to the P2P interface.
- [P2PService(N)/run] Sends event to `handle_behaviour_event`.
- [P2PService(N)/handle_behaviour_event] Filters the event.
- [P2PService(N)/handle_behaviour_event] Deserializes the payload from MessagePack.
- [P2PService(N)/handle_behaviour_event] Sends the payload to `handle_gossip_msg`.
- [P2PService(N)/handle_gossip_message] Sends the confirmation to the ConsensusService via BlockConfirmationFromPeer.
- [ConsensusService(C)/handle_messages] Checks if the confirmation is for a block with a round >= the current round.
- [ConsensusService(C)/handle_messages] Checks if the confirmation is for a height > the current local height.
- [ConsensusService(C)/handle_messages] Verifies the confirmation.
- [ConsensusService(C)/handle_messages] Sends the confirmation to `update_block_proposal`.
 - [ConsensusService(C)/update_proposals] Retrieves proposals for the block height received.
    - If the collection exists:
        - [ConsensusService(C)/update_proposals] Increases the number of confirmations for the proposed block or creates the set if it doesn't exist.
    - If the collection doesn't exist:
        - [ConsensusService(C)/update_proposals] Creates the collection and inserts the received confirmations.
    - [ConsensusService(C)/handle_messages] If the node is not in consolidation, sends the confirmation to `verify_block_proposal_quorum` <- Follow a separate flow.

# Alignment

- [ConsensusService(C)/confirm_build_block_in_place_of_leader] Every `ROUND_CHECK_MISALIGNMENT` rounds, it checks the status of the neighbors' height.
- [ConsensusService(C)/confirm_build_block_in_place_of_leader] If `block_info.height >= height_to_build + 2`, sends DetectedPossibleMisalignment to the BlockService.

---

- [ConsensusService(C)/check_old_block_proposals] Every `CHECK_OLD_BLOCK_PROPOSALS_S` seconds, checks if there are any proposals at local height + 1. In case none are available and higher heights are available, sends DetectedPossibleMisalignment to the BlockService.

---

- [ConsensusService(C)/check_old_block_proposals] During block confirmation retrieval, if a block hash does not match the expected one, sends `DetectedPossibleMisalignment` to the BlockService.

# verify_block_proposal_quorum

- [NODE/CORE] Sends block hash, block height, block round to `verify_block_proposal_quorum`.
- [ConsensusService(C)/verify_block_proposal_quorum] Retrieves the block proposal for the received height and hash.
- [ConsensusService(C)/verify_block_proposal_quorum] If the height is local height + 1 and the block proposal contains the block:
  - TRUE:
      - [ConsensusService(C)/verify_block_proposal_quorum] Checks if the confirmer is a player for the current height.
      - FALSE: Discards the confirmation.
      - TRUE:
          - [ConsensusService(C)/verify_block_proposal_quorum] Checks the quorum status.
          - [ConsensusService(C)/verify_block_proposal_quorum] If quorum is reached:
              - [ConsensusService(C)/verify_block_proposal_quorum] Sets `consolidation_in_progress` to the received height.
              - [ConsensusService(C)/verify_block_proposal_quorum] Sends a message to start consolidation to the NodeInterface via Msg::StartBlockConsolidation().
              - Returns true.
  - FALSE:
      - [ConsensusService(C)/verify_block_proposal_quorum] Otherwise returns false.

- [CoreInterface|NodeInterface(N)/handle_messages] Sends the StartBlockConsolidation message to the WasmService.
- [WasmService(N)/handle_messages] Calls the function `consolidate_block`.
- [WasmService(N)/consolidate_block] Retrieves the fork from the fork_collector.
- [WasmService(N)/consolidate_block] Saves the block in the fork.
- [WasmService(N)/consolidate_block] Merges the fork.
- [WasmService(N)/consolidate_block] Emits the BLOCK_EXEC event.
- [WasmService(N)/consolidate_block] Collects players for the next block.
- [WasmService(N)/consolidate_block] Initializes the fork_collector.
- [WasmService(N)/consolidate_block] Propagates the events for each transaction of the block.
- [WasmService(N)/consolidate_block] Sends the BlockConsolidated message to the BlockService.
- [BlockService(C)/handle_messages] Starts the `finalize_consolidation` function.
- [BlockService(C)/finalize_consolidation] Initializes `actual_round` to 0.
- [BlockService(C)/handle_messages] Initializes `build_in_progress` to false.
- [BlockService(C)/handle_messages] Notifies the alignment service at the new height.
- [BlockService(C)/handle_messages] Notifies the consensus service of the consolidation.
- [BlockService(C)/handle_messages] Notifies the transaction service of the consolidation.

# Check Whether to Build Block

- [TransactionService(C)/check_whether_to_build_block] Checks if in alignment. If so, ends the procedure.
- [TransactionService(C)/check_whether_to_build_block] If the unconfirmed pool length is equal to 1, sends StartTimerToBuildBlock to the BlockService.
- [BlockService(C)/handle_messages] Sleeps for `DEFAULT_TTB_MS`.
- [BlockService(C)/handle_messages] Sends `BuildBlockTimeout` to itself, calls `verify_if_leader_and_build`.
- [BlockService(C)/handle_messages] If the build is not in progress and the block at that height has not yet been built:
- [TransactionService(C

)/check_whether_to_build_block] If the minimum number of transactions to build a block has been reached, sends notification to BlockService via BuildBlock.
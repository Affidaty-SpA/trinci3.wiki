The PoP (Proof of Play) consensus algorithm described in your message includes several phases, each with its own distinct steps and logic for participation, block creation, and rewards. Here's the breakdown of the flow for each phase, using PlantUML diagrams for a visual representation.

---

### **Phase 1: Join Phase**

The **Join Phase** allows a wallet to enter the pool of consensus participants (players). Players are nodes associated with wallets that have a certain amount of TCoin staked.

- A wallet sends `k` units of TCoin to the service wallet "TRINCI".
- TRINCI checks if the wallet is already in the list of players:
  - If the wallet is already in the list, it updates its stake and resets its life points to 3.
  - If the wallet is not in the list, it adds the wallet to the player list, initializes its stake balance to `k`, and sets life points to 3.

![join uml](https://github.com/Affidaty-SpA/trinci3/blob/main/wiki/join_phase.png)

---

### **Phase 2: Play Phase**

In the **Play Phase**, the nodes participate in the creation and validation of blocks. The process involves active participation in block creation (by the leader) and block consolidation.

The leader is determined based on the stake of the players, and once a leader is chosen, they create a block and propagate it. If the leader fails to do so, the other players propose a replacement block.

#### **Steps**:
1. Nodes consolidate the last block and collect relevant data (block hash, transaction hash, etc.).
2. The DRAND system is used to select a leader.
3. The leader constructs and proposes a block.
4. The nodes vote on the proposed block.
5. If the leader is not active, players can propose a replacement block.

![play uml](https://github.com/Affidaty-SpA/trinci3/blob/main/wiki/play_phase.png)

---

### **Phase 3: Reward Phase**

In the **Reward Phase**, players are rewarded for their active participation in the PoP. The reward is given in bitbel (fuel for the blockchain). The process involves extracting a player for each transaction, and the winner receives the bitbel.

#### **Steps**:
1. Players are checked for active participation.
2. For each transaction, a player is chosen to receive the reward.
3. The reward (bitbel) is transferred to the selected player.

![reward uml](https://github.com/Affidaty-SpA/trinci3/blob/main/wiki/reward_pahse.png)

---

### **Phase 4: Eviction Phase**

In the **Eviction Phase**, players who reach 0 life points are expelled from the network and their TCoin are returned. This occurs when the leader fails to create a block and is penalized.

#### **Steps**:
1. If the leader fails to create a block, their life points are reduced.
2. If the leader’s life points reach 0, they are removed from the list of players.
3. The TCoin associated with the expelled player are returned.

![eviction uml](https://github.com/Affidaty-SpA/trinci3/blob/main/wiki/eviction_phase.png)

---

These diagrams encapsulate the key phases of the PoP (Proof of Play) algorithm, explaining how nodes interact, how players are chosen, and how they receive rewards or penalties.
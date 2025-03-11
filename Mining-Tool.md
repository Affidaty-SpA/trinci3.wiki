The mining tool is developed in parallel with TCoin. TCoin is a TAI2 coin whose role is to regulate the minimum parameters of a player. Nodes can be certified by performing a competence test. The competence test consists of invoking the "mining" method that resides in the TCoin smart contract. The mining tool therefore resides in a resource that is the same for all and retrievable from the blockchain database. This is because the goal is to use the same measuring tool for everyone, making it as accessible as possible.

Upon completing a competence test, which is submitted to the blockchain and verified with a positive result, the wallet that submitted the verification transaction will be rewarded with 1 TCoin. The difficulty of the test increases as the number of players grows, but the reward will remain fixed.

To move TCoin from one’s wallet to the TRINCI service wallet, an additional competence test is required. This is to re-certify nodes that have exited the group of players (Slashed/Active exit), ensuring the competence of the node in the new PoP state.

The Mining Tool is a tool that allows the management of multiple nodes, controlling their state in the PoP, the available bitbel units, and offloading the mining test execution workload to a machine that is not already burdened with participating in the PoP.

The Mining Tool operation is represented by the following flow:
![uml](https://github.com/Affidaty-SpA/trinci3/blob/main/wiki/mining.png)

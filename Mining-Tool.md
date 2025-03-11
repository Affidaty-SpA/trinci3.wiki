The mining tool is developed in parallel with TCoin. TCoin is a TAI2 coin whose role is to regulate the minimum parameters of a player. Nodes can be certified by performing a competence test. The competence test consists of invoking the "mining" method that resides in the TCoin smart contract. The mining tool therefore resides in a resource that is the same for all and retrievable from the blockchain database. This is because the goal is to use the same measuring tool for everyone, making it as accessible as possible.

Upon completing a competence test, which is submitted to the blockchain and verified with a positive result, the wallet that submitted the verification transaction will be rewarded with 1 TCoin. The difficulty of the test increases as the number of players grows, but the reward will remain fixed.

To move TCoin from one’s wallet to the TRINCI service wallet, an additional competence test is required. This is to re-certify nodes that have exited the group of players (Slashed/Active exit), ensuring the competence of the node in the new PoP state.

The Mining Tool is a tool that allows the management of multiple nodes, controlling their state in the PoP, the available bitbel units, and offloading the mining test execution workload to a machine that is not already burdened with participating in the PoP.

The Mining Tool operation is represented by the following flow:

@startuml

title Configuration, Mining, and PoP Participation Process

actor User
participant "TRINCI Node" as Node
participant "Mining Tool" as Tool
participant "DLT" as DLT

== Configuration ==
User -> Node : Start and configure
Node -> DLT : Align to DLT state
User -> Tool : Start and configure
User -> Node : Associate user wallet - node wallet

== Mining Flow ==
Tool -> Node : Submit mining start transaction
Node -> DLT : Forward mining start transaction
DLT -> Node : Return receipt
Node -> Tool : Return receipt with mining info
Tool -> Tool : Start mining process with "challenge" from the receipt
Tool -> Node : Submit proof verification transaction
Node -> DLT : Forward verification transaction
DLT -> Node : Verification transaction successfully executed
Node -> Tool : Notify proof validity

== PoP Participation ==
Node -> DLT : Accumulate TCoin in stake through valid proofs
DLT -> Node : Node becomes a PoP player
loop Each Block
  DLT -> DLT : Extract leader player
  DLT -> Node : Designate leader for next block construction
  loop For each transaction of the block
    DLT -> DLT : Extract rewarded player
    DLT -> Node : Player receives fuel ("bitbel") for the transaction
  end
end

@enduml

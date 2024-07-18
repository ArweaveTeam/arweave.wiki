## Coordinated Mining: One Chunk, One Miner

```mermaid
sequenceDiagram
participant Miner1
participant Miner2
participant Exit Node

Note over Miner1: Compute VDF
Note over Miner1: Compute H0
Note over Miner1: Compute H1 > Difficulty
Miner1->>Exit Node: POST Solution to /coordinated_mining/publish<br/>RESPONSE: empty
Note over Exit Node: Validate solution and gossip block
```

## Coordinated Mining: Two Chunk, Two Miners

```mermaid
sequenceDiagram
participant Miner1
participant Miner2
participant Exit Node

Note over Miner1: Compute VDF
Note over Miner1: Compute H0
Note over Miner1: Compute H1 < Difficulty
Miner1->>Miner2: POST H0,H1 to /coordinated_mining/h1<br/>RESPONSE: empty
Note over Miner2: Compute H2 > Difficulty
Miner2->>Miner1: POST H2 to /coordinated_mining/h2<br/>RESPONSE: empty
Miner1->>Exit Node: POST Network Solution /coordinated_mining/publish<br/>RESPONSE: empty
Note over Exit Node: Validate solution and gossip block
```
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

## Pool Mining: Solo Miner

```mermaid
sequenceDiagram
participant Miner
participant Pool Server

Miner->>Pool Server: GET /jobs<br/>RESPONSE: VDF,PartialDifficulty
Note over Miner: Compute H0
Note over Miner: Compute H1/H2 > PartialDifficulty
Miner->>Pool Server: POST Solution to /partial_solution<br/>RESPONSE: accepted/rejected/stale
Note over Pool Server: Validate solution and gossip block
```

## Pool Mining: Solo Coordinated Mining Cluster

```mermaid
sequenceDiagram
participant Miner1
participant Miner2
participant Exit Node
participant Pool Server

Exit Node->>Pool Server: GET /jobs<br/>RESPONSE: VDF,PartialDifficulty
Miner1->>Exit Node: GET /jobs<br/>RESPONSE: VDF,PartialDifficulty
Note over Miner1: Compute H1 < Difficulty, H1 > PartialDifficulty
Miner1->>Exit Node: POST Partial Solution to /partial_solution<br/>RESPONSE: accepted/rejected/stale
Exit Node->>Pool Server: POST Partial Solution to /partial_solution<br/>RESPONSE: accepted/rejected/stale
Miner1->>Miner2: POST H0,H1 to /coordinated_mining/h1<br/>RESPONSE: empty
Note over Miner2: Compute H2 > Difficulty
Miner2->>Miner1: POST H2 to /coordinated_mining/h2<br/>RESPONSE: empty
Miner1->>Exit Node: POST Network Solution to /partial_solution<br/>RESPONSE: accepted/rejected/stale
Exit Node->>Pool Server: POST Network Solution to /partial_solution<br/>RESPONSE: accepted/rejected/stale
Note over Pool Server: Validate solution and gossip block
```

## Coordinated Mining Through Pool

```mermaid
sequenceDiagram
participant Miner1
participant Miner2
participant Exit Node
participant Pool Server

Exit Node->>Miner1: GET /coordinated_mining/partition_table<br/>RESPONSE: Partitions
Exit Node->>Miner2: GET /coordinated_mining/partition_table<br/>RESPONSE: Partitions
Exit Node->>Pool Server: POST /pool_cm_jobs<br/>RESPONSE: PoolCMJobs
Exit Node->>Miner1: POST /pool_cm_jobs<br/>RESPONSE: empty
Exit Node->>Miner2: POST /pool_cm_jobs<br/>RESPONSE: empty

Note over Miner1: Compute H1 < Difficulty, H1 > PartialDifficulty
Miner1->>Exit Node: POST Partial Solution to /partial_solution<br/>RESPONSE: accepted/rejected/stale
Exit Node->>Pool Server: POST Partial Solution to /partial_solution<br/>RESPONSE: accepted/rejected/stale
Miner1->>Miner2: POST H0,H1 to /coordinated_mining/h1<br/>RESPONSE: empty

XXXXXXX

Note over Miner1: Compute H2 > Difficulty
Miner2->>Miner1: POST H2 to /coordinated_mining/h2<br/>RESPONSE: empty
Miner1->>Exit Node: POST Network Solution to /partial_solution<br/>RESPONSE: accepted/rejected/stale
Exit Node->>Pool Server: POST Network Solution to /partial_solution<br/>RESPONSE: accepted/rejected/stale
Note over Pool Server: Validate solution and gossip block
```
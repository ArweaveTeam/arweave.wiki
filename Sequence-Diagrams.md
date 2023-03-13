# VDF Calculation

```mermaid
%%{
  init: {
    'theme': 'neutral'
  }
}%%
sequenceDiagram
participant ar_nonce_limiter
participant ar_nonce_limiter worker
participant ETS
participant ar_events

Note over ar_nonce_limiter: init/1

Note over ar_nonce_limiter: ar_node:get_current_block/1
ETS->>ar_nonce_limiter: node_state, current
ETS->>ar_nonce_limiter: node_state, {block, H}
loop repeat STORE_BLOCKS_BEHIND_CURRENT times
Note over ar_nonce_limiter: ar_node:get_blocks/2
ETS->>ar_nonce_limiter: node_state, {block, H}
end

Note over ar_nonce_limiter: start_worker/1
ar_nonce_limiter->>ar_nonce_limiter worker: spawn worker/0
```
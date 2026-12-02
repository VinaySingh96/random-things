# Project Follow-Up Questions

## Reliability
- What if the service restarts mid-batch?
- How do you avoid losing events between read and acknowledgement?
- Can the same event be processed twice? Is the side effect idempotent?
- How do you recover poison messages?
- How do you detect silent data loss?

## Scale
- What is current measured traffic vs projected traffic?
- What is the bottleneck: network, CPU, DB, broker, provider quota?
- What happens when one tenant is much larger than others?
- How do you load test and set capacity limits?

## Data correctness
- What is the event identity/deduplication key?
- How do you handle late and out-of-order events?
- How do you evolve schemas?
- What is the source of truth?
- How do you reconcile aggregate counts?

## Ownership
- Which components did you personally design and implement?
- What alternatives did you reject and why?
- What incident or bug changed your design?
- What would you change with another two weeks?

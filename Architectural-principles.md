#### Architectural principles

- apps should be able to be deployed independently and function alone or in concert
- apps communicate asynchronously with each other through events (and only events). Have a look at event driven -
 architecture if you're not familiar
- apps should be written in whatever language seems right
all data must be encrypted at rest and in transit
- the environment should be simple to deploy
- the environment should be as secure as we can make it
- the event store is the source of truth
- we value making the environment resiliant and easy to change over keeping costs down

Technical decisions should be filtered through these principles.
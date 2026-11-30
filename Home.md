<p align="center">
  <img src="https://github.com/neuroglia-io/cloud-streams/raw/main/assets/logo-typing.png" height="300px" alt="Cloud Streams"/>
</p>

Cloud Streams captures [cloud events](https://cloudevents.io/), stores them durably and in order, and delivers them to the subscribers that want them: filtered, transformed, retried until they're acknowledged, and replayable from any point in time. Everything is declared with resources, in the manner of Kubernetes objects, and managed with an API, a dashboard, `kubectl`, or an AI agent over MCP.

```mermaid
flowchart LR
  P[Publishers] -- POST /api/events/pub --> G[Gateway]
  F[Kafka, NATS, AMQP, SQS, Pub/Sub,<br/>Service Bus, PostgreSQL] -- feeds --> G
  G -- admitted events --> K[(KurrentDB stream<br/>and partitions)]
  K --> B[Broker]
  B -- subscriptions --> S[HTTP, Kafka, NATS, AMQP,<br/>SQS, SNS, Pub/Sub, Service Bus,<br/>Knative, other gateways]
```

## Where to start

| If you want to... | Read |
|---|---|
| run Cloud Streams and deliver a first event | [Getting started](Getting-Started) |
| understand cloud events, streams, partitions and resources | [Concepts](Concepts) |
| choose which events a subscription delivers, and from where | [Subscriptions](Subscriptions) |
| understand retries, dead letters, ordering, batches and acknowledgements | [Delivery](Delivery) |
| control what publishers may publish, and validate it | [Ingestion](Ingestion) |
| deliver to, or consume from, Kafka, NATS, AMQP, the clouds or PostgreSQL | [Transports](Transports) |
| isolate tenants, teams or environments | [Namespaces](Namespaces) |
| secure the dashboard, the API and ingestion | [Security](Security) |
| run on Kubernetes, with custom resources and an operator | [Kubernetes](Kubernetes) |
| work with Knative Eventing | [Knative](Knative) |
| inspect events, use the dashboard, and monitor | [Operations](Operations) |
| call the APIs, MCP, or the CloudEvents Subscriptions API | [API reference](API-Reference) |
| upgrade to a new major version | [UPGRADING.md](https://github.com/neuroglia-io/cloud-streams/blob/main/UPGRADING.md) |

## Features



- **Streaming**: Cloud Streams allows users to stream cloud events in real-time, ensuring that all relevant data is captured and processed as soon as it becomes available. This feature is especially useful for applications that require real-time data processing, such as financial trading or IoT applications.
- **Filtering**: Cloud Streams provides powerful filtering capabilities, allowing users to filter cloud events based on declarative rules, in CloudEvents SQL, on attributes or with jq expressions. This ensures that only relevant data is captured and processed, reducing processing time and improving overall system performance.
- **Persistence**: Cloud Streams ensures that all consumed cloud events are persisted, guaranteeing that data is not lost and will eventually be delivered to the appropriate consumers. This feature is especially useful for mission-critical applications where data loss is not acceptable.
- **Routing**: Cloud Streams provides flexible routing capabilities, allowing users to route cloud events based on declarative rules. This ensures that data is sent to the correct consumers, reducing data processing errors and improving system efficiency.
- **Transports**: Cloud Streams delivers cloud events over HTTP, to Kafka topics, NATS subjects, AMQP exchanges, Amazon SQS queues and SNS topics, Google Cloud Pub/Sub topics, Azure Service Bus queues and topics, and other Cloud Streams instances, and consumes them over HTTP and from Kafka topics, NATS subjects, AMQP queues, SQS queues, Pub/Sub subscriptions, Service Bus queues and subscriptions, and PostgreSQL outboxes and changes.
- **Knative**: Knative sources and triggers deliver to Cloud Streams gateways, subscriptions deliver to Knative Services, Brokers and Channels by reference, and subscribers may reply with cloud events, as Knative subscribers do.
- **Signed deliveries**: Cloud Streams signs the deliveries of the endpoints that ask for it following the Standard Webhooks specification, so that subscribers can verify them with off-the-shelf libraries, and its gateways verify the signatures of their publishers the same way.
- **Mutations**: Cloud Streams offers the capability to modify incoming events prior to sending them to subscribers, which allows for backward compatibility and the ability to remove or transform sensitive data.
- **Fault Tolerance**: Cloud Streams provides fault tolerance by implementing atomic, configurable retry policies that enable brokers to resend missed events to a consumer that was previously unavailable or that responded with a non-success status code. This ensures that all missed events are eventually received by the consumer in the order they were originally posted. The retry policy enables potential errors to be fixed at the consumer level, without the risk of losing data.
- **Playback**: Cloud Streams provides playback capabilities, allowing users to play back previously captured cloud events. This can be useful for debugging, testing, or catastrophic recovery purposes. With this feature, users can recover from system failures or data corruption by replaying previously captured events.


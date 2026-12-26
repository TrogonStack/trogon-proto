# Document NATS Micro Services

Use `trogon.nats.micro.v1alpha1` options when a protobuf service should also describe its NATS Services contract.

Clients and servers can read the same options from protobuf descriptors. A runtime still has to register the endpoints, send requests and process replies.

## Annotate a Service

```protobuf
syntax = "proto3";
package acme.orders.v1;

import "trogon/nats/micro/v1alpha1/options.proto";

service OrderService {
  option (trogon.nats.micro.v1alpha1.service) = {
    version: "1.0.0"
    description: "Order command and query endpoints"
    metadata: { key: "owner" value: "orders" }
    subject_layout: SUBJECT_LAYOUT_PACKAGE_METHOD
  };

  rpc GetOrder(GetOrderRequest) returns (Order) {
    option (trogon.nats.micro.v1alpha1.method) = {
      metadata: { key: "operation" value: "read" }
    };
  }

  rpc WatchOrders(WatchOrdersRequest) returns (stream Order) {
    option (trogon.nats.micro.v1alpha1.method) = {
      stream_end_header: "Orders-Stream-End"
    };
  }
}

message GetOrderRequest {}
message WatchOrdersRequest {}
message Order {}
```

The service discovery name defaults to `OrderService`, and the endpoint name defaults to the protobuf RPC method name.

`version`, `description`, and `metadata` are service discovery metadata. They are not extra subject segments.

## Derive the request subject

Read `subject_layout` from the service. Use the original protobuf names, including case, even when a language generator exposes `getOrder` or `get_order`.

| Layout | Subject for `GetOrder` |
| --- | --- |
| `SUBJECT_LAYOUT_UNSPECIFIED` or omitted | Keep the existing binding's convention. |
| `SUBJECT_LAYOUT_PREFIX_SERVICE_METHOD` | With the configured prefix `shop.v1`, publish to `shop.v1.OrderService.GetOrder`. |
| `SUBJECT_LAYOUT_PACKAGE_METHOD` | Use `acme.orders.v1.GetOrder` directly from the package and method descriptors. |

The prefix comes from deployment configuration. For the package layout, require a nonempty protobuf package and check for duplicate RPC names among services sharing the same subjects. Reject unknown layouts before publishing or subscribing. Upgrade both ends to understand a layout before relying on it. An older reader can ignore a new field.

Keep discovery metadata separate. Service `metadata` is copied to service discovery and method `metadata` to endpoint discovery. The subject layout leaves both discovery names unchanged.

## Finish a server stream

For `WatchOrders`, send one request to `acme.orders.v1.WatchOrders` with a private reply inbox. Each data reply carries one encoded `Order`. The server sends one final reply with `Orders-Stream-End: true`, even if it produced zero orders.

Check each reply in order.

1. If `Nats-Service-Error-Code` is present, report the service error, even when the end header is also present.
2. If the configured header has the value `true`, finish successfully without yielding another item.
3. Otherwise, decode one output message. An empty payload can encode a valid protobuf message.

Set `stream_end_header` only on a server-streaming method. Use a valid, nonempty NATS header name distinct from the service error and content type headers. An absent option leaves completion unspecified. A client that requires this convention must reject that stream before sending the request. A lost connection before the final reply interrupts the stream.

## Signal Payload Format

Use `content_type` to restrict the NATS message payload format. This is the per-message NATS `Content-Type` header, not NATS service or endpoint metadata. Generated clients send one concrete `Content-Type` per message, and generated handlers use the incoming header to decode request and response payloads. If unset, generators support both protobuf and protobuf JSON.

`CONTENT_TYPE_PROTOBUF` maps to `application/protobuf`. `CONTENT_TYPE_JSON` maps to `application/json`.

`CONTENT_TYPE_UNSPECIFIED` is the default and means both `CONTENT_TYPE_PROTOBUF` and `CONTENT_TYPE_JSON` are supported. It does not put both content types on one message.

When the incoming message has no `Content-Type` header, generated handlers treat it as `CONTENT_TYPE_PROTOBUF`.

Set `content_type` only to restrict the service to one format.

## Error Contract

Use the existing `trogon.error.v1alpha1` annotations for structured error details.

Do not encode structured error details in NATS metadata. Typed details belong in `google.rpc.Status.details` or Trogon-owned error payload messages.

## Runtime Boundaries

Keep runtime and deployment behavior out of the proto contract unless it is stable service semantics.

Do not model these in the first NATS micro proto contract:

- queue group selection
- credentials or authorization
- retry policy
- pending limits
- JetStream KV or object-store side effects
- process topology

Those settings belong to runtime configuration until their semantics are stable enough to become part of the protobuf contract.

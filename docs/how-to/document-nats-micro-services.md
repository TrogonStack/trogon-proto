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

  rpc GetOrderHistory(GetOrderHistoryRequest) returns (OrderHistory) {
    option (trogon.nats.micro.v1alpha1.method) = {
      endpoint_subject: "orders.history"
    };
  }
}

message GetOrderRequest {}
message GetOrderHistoryRequest {}
message Order {}
message OrderHistory {}
```

The service discovery name defaults to `OrderService`, and the endpoint name defaults to the protobuf RPC method name.

Service `version`, `description` and `metadata` describe the service in discovery. Method `metadata` describes the endpoint. Neither contributes subject tokens.

## Derive the request subject

Use `subject_layout` to derive the subject for every method without an override. Use the original protobuf names, including case, even when a language generator exposes `getOrder` or `get_order`.

| Layout | Subject for `GetOrder` |
| --- | --- |
| `SUBJECT_LAYOUT_UNSPECIFIED` or omitted | Keep the existing binding's convention. |
| `SUBJECT_LAYOUT_PREFIX_SERVICE_METHOD` | With the configured prefix `shop.v1`, publish to `shop.v1.OrderService.GetOrder`. |
| `SUBJECT_LAYOUT_PACKAGE_METHOD` | Use `acme.orders.v1.GetOrder` directly from the package and method descriptors. |

For the prefix layout, supply the prefix through deployment configuration. For the package layout, require a nonempty protobuf package. Reject unknown layouts before routing.

## Remap one method

Set `method.endpoint_subject` when a derived name is too long, collides with another RPC, or needs to match an existing endpoint. In the example, `GetOrderHistory` uses exactly `orders.history` under either layout. The service prefix, package and method name contribute no additional tokens. The RPC name and its input and output types stay the same.

Clients and servers must resolve the same concrete subject for each method.

1. If the method sets `endpoint_subject`, use its literal value. Otherwise derive the subject from the service layout. An explicitly empty override is an error.
2. Validate the resolved subject before sending requests or registering endpoints. Reject empty tokens, whitespace, wildcards and names that exceed the deployment's token or byte limits. Never silently truncate a subject.
3. Check for collisions between distinct RPCs in the same subject space, including collisions between an override and a derived name. Align publish and subscribe permissions with the resolved subjects.

Publish each request once. During a migration, a server can temporarily accept both subjects while clients upgrade. Older readers may ignore new options, so check both sides before retiring the old route.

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

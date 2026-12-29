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
    subject_layouts: [
      SUBJECT_LAYOUT_PREFIX_SERVICE_METHOD,
      SUBJECT_LAYOUT_PACKAGE_METHOD
    ]
  };

  rpc GetOrder(GetOrderRequest) returns (Order) {
    option (trogon.nats.micro.v1alpha1.method) = {
      metadata: { key: "operation" value: "read" }
    };
  }

  rpc GetOrderHistory(GetOrderHistoryRequest) returns (OrderHistory) {
    option (trogon.nats.micro.v1alpha1.method) = {
      endpoint_subjects: ["orders.history", "legacy.orders.history"]
    };
  }
}

message GetOrderRequest {}
message GetOrderHistoryRequest {}
message Order {}
message OrderHistory {}
```

The service discovery name defaults to `OrderService`. A method with one subject uses the RPC name as the default endpoint name. For multiple subjects, use the subject in discovery to identify each route.

Service `version`, `description` and `metadata` describe the service in discovery. Method `metadata` describes the endpoint. Neither contributes subject tokens.

## Derive the request subject

Use `subject_layouts` to declare how a binding can derive subjects for methods without overrides. Use the original protobuf names, including case, even when a language generator exposes `getOrder` or `get_order`.

| Layout | Subject for `GetOrder` |
| --- | --- |
| Omitted, `[]` or `[SUBJECT_LAYOUT_UNSPECIFIED]` | Keep the existing binding's convention. |
| `SUBJECT_LAYOUT_PREFIX_SERVICE_METHOD` | With the configured prefix `shop.v1`, publish to `shop.v1.OrderService.GetOrder`. |
| `SUBJECT_LAYOUT_PACKAGE_METHOD` | Use `acme.orders.v1.GetOrder` directly from the package and method descriptors. |

For the prefix layout, supply the prefix through deployment configuration. For the package layout, require a nonempty protobuf package. Reject unknown layouts before routing.

## Remap one method

Set `method.endpoint_subjects` when a derived name is too long, collides with another RPC, or needs to match an existing endpoint. A nonempty list replaces all derived subjects for that method. In the example, `GetOrderHistory` accepts `orders.history` and `legacy.orders.history`. Neither layout adds another subject. The RPC name and its input and output types stay the same.

Omitting `endpoint_subjects` or setting it to `[]` inherits the service layouts. An empty string inside the list, as in `[""]`, is invalid.

## Register every subject on the server

Resolve and validate all routes before registering the service. With the prefix `shop.v1`, the example produces these registrations.

| Handler | Subjects |
| --- | --- |
| `GetOrder` | `shop.v1.OrderService.GetOrder`, `acme.orders.v1.GetOrder` |
| `GetOrderHistory` | `orders.history`, `legacy.orders.history` |

Register the same handler once per distinct subject. Reject a subject claimed by different RPCs in the same subject space. On both ends, reject empty tokens, whitespace, control characters, wildcards and subjects that exceed the deployment's token or byte limits. Grant access to each active route.

## Select one subject on the client

List order carries no priority. If only one distinct subject remains, use it automatically. Otherwise configure the client to choose a subject by value for each RPC. Reject a missing or undeclared choice before publishing. Never send a request to every subject or switch subjects after a timeout. The original request may already have completed.

For example, select `orders.history` on new clients while older clients continue to use `legacy.orders.history`. Remove the old subject and its grants after the last old client moves.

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

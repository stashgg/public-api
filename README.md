# public-api

Used to store protos and auto-generated clients for public- and external-facing APIs.

## Structure

- `/proto/server` contains the protobuf definitions for the server-side shop APIs communicating with the game backend.
- `/gen` contains the auto-generated API clients and swagger files used to validate the protos (each binary using these protos should generate their own clients).

### Shop Services

- `server/shop/catalog/v1/` - Catalog-related protobuf definitions
  - `enums.proto` - Enumeration definitions (CatalogItemType, ChainLinkStatus)
  - `service.proto` - Catalog gRPC service definitions and request/response messages

- `server/shop/purchase/v1/` - Purchase/transaction management protobuf definitions
  - `enums.proto` - Enumeration definitions (Platform, PurchaseSource, PurchaseRegistrationStatus, CancellationStatus)
  - `service.proto` - Purchase gRPC service definitions and request/response messages

- `server/shop/user/v1/` - User/player management protobuf definitions
  - `service.proto` - User gRPC service definitions and request/response messages

## Key Design Decisions

1. **Field Names**: All protobuf field names closely match the JSON tags from the original alpha API schema.
2. **Polymorphism**: `CatalogItem` uses protobuf's `oneof` feature to represent multiple types of items.
3. **Big Integers**: Go's `big.Int` fields are represented as `string` fields in protobuf for maximum precision and compatibility.
4. **Timestamps**: Go's `time.Time` is mapped to `google.protobuf.Timestamp`.

## Prerequisites

- **Go** – for protobuf/OpenAPI code generation (see `install-tool.sh`).
- **Node.js** – for Swagger merge, Redoc, and OpenAPI client generation.
- **Java 11+** – required only when generating API clients (TypeScript, Java, Python, C#). The client generator is Java-based.

## Code Generation

Generate all code (Go, OpenAPI specs, docs) and API clients for all supported languages:

```bash
make gen
# or:
./gen.sh
./gen.sh all
```

Generate clients for a single language:

```bash
./gen.sh typescript   # TypeScript (Fetch API)
./gen.sh java         # Java (native HttpClient)
./gen.sh python       # Python (urllib3)
./gen.sh csharp       # C# (HttpClient, netstandard2.0)
```

Clients are framework-agnostic. Each language is generated for both **egress** (shop APIs) and **ingress** (studio APIs) from their merged OpenAPI specs.

Lint protobuf files:

```bash
make lint
```

Format protobuf files:

```bash
make format
```

## Generated Output

Generation produces:

- Go structs and gRPC client/server code
- gRPC-Gateway HTTP/JSON bindings
- OpenAPI v2 (swagger) documentation
- API clients for TypeScript, Java, Python, and C# for both egress and ingress (when requested via `./gen.sh [language]`)

Generated files are in the `gen/` directory and are not committed. Each consuming project should generate its own clients as needed.

### Generated Output Structure

Running `make gen` or `./gen.sh all` creates:

```
gen/
├── proto/                    # Generated Go code
│   └── server/...
├── openapiv2/                 # Per-service OpenAPI/Swagger specs
│   └── server/...
├── clients-egress/            # Egress API clients (shop: catalog, user, purchase)
│   ├── typescript/
│   ├── java/
│   ├── python/               # package: stash_api
│   └── csharp/
└── clients-ingress/          # Ingress API clients (studio)
    ├── typescript/
    ├── java/
    ├── python/               # package: stash_api_ingress
    └── csharp/
```

Merged Swagger and Redoc HTML are written to `docs/gen/`.

### Managed Catalog API

The Managed Catalog read API is a partner-facing ingress API: `GET /sdk/studio/{shop_id}/products` and `GET /sdk/studio/{shop_id}/products/{product_id}`, authenticated with an HMAC-SHA256 signature in the versioned `x-stash-hmac-signature` header, signed over a millisecond timestamp and the empty request body. The legacy `stash-hmac-signature` header is deprecated; only ListProducts, GetProduct, GetLoyalty and GetPlayerLoyalty still accept it, so sign new integrations with the versioned header. Products are addressed by the partner-defined product ID (SKU). It is defined by `server/ingress/studio/v1/service.proto` and `server/ingress/server.proto` in this repo.

Documentation is generated from the `server/ingress` protos:

| Output | Location | How it is produced |
|--------|----------|--------------------|
| **Redoc (standalone)** | `docs/gen/redoc.ingress.v1.html` | Built from `docs/gen/swagger.ingress.v1.json` |
| **OpenAPI JSON** | `docs/gen/swagger.ingress.v1.json` | Merged from the generated `server/ingress/studio/v1`, `server/ingress/loyalty/v1`, `server/ingress/localization/v1` and `server/ingress/server` OpenAPI specs per `docs/config/swagger-merger-ingress-config.json` |

When the Managed Catalog endpoints or schemas change, edit the `server/ingress` protos and run `./gen.sh` to regenerate the merged `docs/gen/` outputs.

### Loyalty Config API

The Loyalty Config API lets a partner backend configure a shop's loyalty program: `GET /sdk/studio/{shop_id}/loyalty/config` reads the configuration in the shape `PUT /sdk/studio/{shop_id}/loyalty/config` accepts, and the `PUT` creates or updates one season with the display settings, bonuses and reward products it depends on, can set or remove the shop's spend conversion table (`spend_conversion`), and can turn the program on (`activate`). Both are defined by `server/ingress/loyalty/v1/service.proto` and published in the same merged ingress docs as the Managed Catalog API.

- **Signing:** both the `GET` and the `PUT` accept only the versioned `x-stash-hmac-signature` header, signed over the request body exactly as sent (empty for the `GET`); the legacy `stash-hmac-signature` header is rejected with `401` (`UNAUTHENTICATED`). The signing steps are in the ingress description in `docs/config/swagger-merger-ingress-config.json`.
- **Body size:** Stash verifies a signature against the exact bytes for bodies up to 18 KiB (18,432 bytes); a larger body may be refused with `401` (`UNAUTHENTICATED`) even when it is correctly signed.
- **Bonuses:** a shop holds at most one loyalty points bonus and at most one loyalty currency bonus, and may hold several in-game currency bonuses. A configuration that would create a second loyalty points or loyalty currency bonus is refused with `400` (`INVALID_ARGUMENT`).

### About Swagger Files

- **Service files** (`service.swagger.json`) are rich with API endpoints and full documentation
- **Non-service files** (like `common.swagger.json`, `enums.swagger.json`) are minimal because they only contain type definitions, not REST endpoints
- This is normal behavior - only protobuf `service` definitions generate REST APIs

## REST API Endpoints

The gRPC services are automatically exposed as REST endpoints via grpc-gateway:

### Catalog Service (`server.shop.catalog.v1.CatalogService`)
- **GET** `/api/v1/catalog` - Retrieve the product catalog

### Purchase Service (`server.shop.purchase.v1.PurchaseService`)
- **POST** `/api/v1/purchase/register` - Register purchase intent
  ```json
  {
    "user_id": "string (required)",
    "transaction_id": "string (required)",
    "platform": "Platform enum (optional: 0, 1, 2, 3)",
    "browser": "string (optional, e.g., 'Chrome/91.0', 'any')",
    "device_id": "string (optional, for fraud prevention)", 
    "source": "PurchaseSource enum (optional: 0, 1, 2)",
    "registrations": [
      {
        "product_id": "string (SKU, required if guid not present)",
        "guid": "string (UUID, required if product_id not present)",
        "price_id": "string (required if price not present, typically same as product_id SKU)",
        "price.currency": "string (ISO-4217, e.g., 'USD')",
        "price.amount": "uint32 (required if price_id not present, integer, e.g., 999 for $9.99)",
        "quantity": "uint32 (required, > 0)"
      }
    ]
  }
  ```

- **POST** `/api/v1/purchase/cancel` - Cancel pending purchase
  ```json
  {
    "user_id": "string (required)",
    "transaction_id": "string (required)"
  }
  Response: {
    "status": "CANCELLED | TRANSACTION_NOT_FOUND | ALREADY_COMPLETED",
    "message": "string (optional)",
    "transaction_id": "string"
  }
  ```

- **POST** `/api/v1/purchase/confirm` - Confirm and complete purchase
  ```json
  {
    "user_id": "string (required)",
    "transaction_id": "string (required)",
    "extra_in_game_currency": "uint32 (optional)",
    "extra_loyalty_points": "uint32 (optional)",
    "extra_loyalty_credits": "uint32 (optional)"
  }
  Response: {
    "results": [
      {
        "product_id": "string (SKU, required if guid not present)",
        "guid": "string (UUID, required if product_id not present)",
      }
    ],
    "transaction_id": "string"
  }
  ```

### User Service (`server.shop.user.v1.UserService`)
- **POST** `/api/v1/user` - Get or create a player
  ```json
  {
    "player_id": "string (required, min_len=1)"
  }
  ```

## JSON Format Handling

### Enum Values
- **Recommended**: Always emit enum values as integers for [wire-safety](https://protobuf.dev/programming-guides/json/#wire-safe) when adding new enum values
- **In JSON**: Parsers accept both enum names (strings) and integer values, but integers are safer for schema evolution
- **Example**: `"platform": 1` (integer) is preferred over `"platform": "PLATFORM_IOS"` (string)

### Field Names
- **Default behavior**: Protobuf JSON converts field names to lowerCamelCase (e.g., `product_id` → `productId`)  
- **Parser requirement**: Must accept both lowerCamelCase and original proto field names
- **Implementation options**: Can be configured to use original proto field names instead
- **More details**: See [JSON Options documentation](https://protobuf.dev/programming-guides/json/#json-options)

## Validation Rules

The protobuf definitions include comprehensive validation:

- **String fields**: Required fields have `min_len=1` validation
- **Currency codes**: Exactly 3 characters (e.g., "USD", "EUR")
- **Price amounts**: Must match decimal number pattern
- **Unsigned integers**: Player level and purchase limits use `uint32`. The player's balances use `uint64`: the deprecated single `in_game_currency` and each `wallet` balance
- **Dual identifiers**: Catalog items have both `guid` (optional UUID v4) and `product_id` (required SKU)
- **UUID validation**: GUID fields use `validate.rules.string.uuid = true` constraint
- **Consolidated structure**: Response messages inline all sub-types to prevent namespace conflicts

## Purchase Flow

The purchase system follows a 3-step transaction model:

1. **Register** (`/api/v1/purchase/register`) - Create purchase intent
   - Validates product availability and pricing
   - Returns offer statuses for each item
   - Creates transaction context

2. **Cancel** (`/api/v1/purchase/cancel`) - Cancel pending purchase (optional)
   - Cancels the transaction if payment fails or user backs out
   - Frees up reserved inventory
   
3. **Confirm** (`/api/v1/purchase/confirm`) - Complete the purchase
   - Processes payment and delivers items
   - Supports optional bonus rewards (in-game currency, loyalty points/credits)
   - Returns final purchase results

### Special Considerations

1. **gRPC-Gateway compatibility**: Services include HTTP annotations for REST API generation.
2. **Validation rules**: Messages include validation constraints for data integrity.
3. **Unsigned integers**: Fields that can't be negative use `uint32` instead of `int32`.
4. **Dual identifiers**: Catalog items support both `guid` (optional UUID) and `product_id` (required SKU).
5. **Consolidated messages**: All response sub-messages are inlined to avoid namespace conflicts.
6. **Optional price**: When price amount or ID is not specified, the item is treated as free.

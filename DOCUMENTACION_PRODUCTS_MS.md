# `waiona-products-ms` — Documentación

**Rol:** catálogo — productos, categorías, combos, precios, impuestos, descuentos, imágenes. Es el servicio con más superficie del sistema (13 dominios, 64 operaciones).

## Transporte

Un solo transporte de negocio: **gRPC**, servidor únicamente. No hay ningún evento — este servicio nunca emite ni consume nada por NATS, así que no tiene cliente NATS (a diferencia de `auth-ms`). HTTP solo para `/health` y `/metrics`.

## Contrato gRPC

`src/proto/products.proto` — paquete `products`, servicio `ProductsService`, 64 RPCs, `keepCase: true`. Organizado en 13 dominios; casi todos siguen el mismo patrón CRUD (`FindAll` paginado, `FindOne`, `Create`, `Update`, `Delete`).

### Products, Categories, Combos

| Dominio | Ruta REST | RPCs |
|---|---|---|
| Categories | `/api/categories` | `CategoriesFindAll`, `CategoriesFindTree`, `CategoriesFindOne`, `CategoriesCreate`, `CategoriesUpdate`, `CategoriesDelete` |
| Products | `/api/products` | `ProductsFindAll`, `ProductsFindOne`, `ProductsCreate`, `ProductsUpdate`, `ProductsDelete` |
| Combos | `/api/combos` | `CombosFindAll`, `CombosFindOne`, `CombosCreate`, `CombosUpdate`, `CombosDelete` |

`CategoriesFindTree` es el único RPC sin request real (`Empty {}`); responde un árbol recursivo (`CategoryTreeNode` se referencia a sí mismo en `children`).

`Combo` tiene `items: [{productId, productName, quantity}]` anidado. **Detalle no obvio:** `CombosUpdate` envuelve `items` en un mensaje (`ComboItemsWrapper`) en vez de mandarlo como `repeated` suelto — un campo `repeated` de proto3 no distingue "no lo mandé" de "mandé lista vacía" (ambos decodifican `[]`), lo que rompía la validación `@ArrayMinSize(1)` en cada update que no tocaba los items. Con el wrapper, "wrapper ausente" = no tocar items.

### Imágenes

| Dominio | Ruta REST | RPCs |
|---|---|---|
| Product Images | `/api/product-images` | `Create`, `Upload`, `FindByProduct`, `FindOne`, `Update`, `Delete` |
| Combo Images | `/api/combo-images` | mismo set, sobre `comboId` |

`Upload` recibe el archivo como `bytes` nativo de proto3 (no base64-en-string) — el gateway pasa `file.buffer` directo desde Multer, sin conversión. El servicio sube a Cloudinary y devuelve la URL pública.

### Taxation, Pricing

| Dominio | Ruta REST | RPCs |
|---|---|---|
| Taxes | `/api/taxes` | CRUD estándar |
| Product Taxes | `/api/products/:productId/taxes` | `Create`, `FindByProduct` (paginado), `FindOne`, `Update`, `Delete` — `ProductTaxResponse` incluye el `Tax` anidado si está cargado |
| Product Pricing | `/api/product-pricing` | CRUD + `FindByProduct` (sin paginar, 1 resultado) |
| Combo Pricing | `/api/combo-pricing` | CRUD + `FindByCombo` |
| Pricing Calculation | `/api/pricing/calculate/*` | `PricingCalculatePreview` (dto libre), `PricingCalculateProduct`, `PricingCalculateCombo` — devuelven `PriceBreakdown` (10 campos `double`: margen, descuento, impuestos, cupón, total) |

### Discounts

| Dominio | Ruta REST | RPCs |
|---|---|---|
| Discounts | `/api/discounts` | CRUD estándar |
| Discount Product Targets | `/api/discounts/:discountId/targets/products` | `Create`, `FindByDiscount` (paginado), `Delete` |
| Discount Combo Targets | `/api/discounts/:discountId/targets/combos` | mismo set, sobre combos |

## Convenciones de tipado del `.proto`

- **Paginación:** proto3 no tiene genéricos — cada recurso paginado tiene su propio mensaje `Paginated<Recurso>` (`data`, `total`, `page`, `limit`, `totalPages`, `hasNextPage`).
- **Dinero/porcentajes:** siempre `double` (`unitPrice`, `salePrice`, `value`, todo `PriceBreakdown`).
- **Enums** (moneda, unidad de medida): `string`, no `enum` de proto — evita el problema del valor-cero-por-default y matchea el patrón usado para `role` en `auth.proto`.
- **Nullable/ausente:** keyword `optional` en los campos escalares que pueden faltar (`description`, `parentId`, `measurementValue`).

## Manejo de errores

Mismo diseño que `auth-ms`: `RpcException({status, message})` en los services, `src/common/filters/grpc-exception.filter.ts` lo codifica como `details: "status|message"`, y el gateway lo desarma al HTTP status/mensaje original. Ejemplo real: crear un producto con `categoryId` inexistente responde `400 {"message": "Categoría con id 9999 no encontrada"}`, no un 500 genérico.

## Estructura relevante

```
src/
├── proto/products.proto
├── common/
│   ├── filters/grpc-exception.filter.ts
│   └── grpc/paginate.util.ts             helper compartido: PaginatedResponseDto -> shape del .proto
├── categories/ products/ combos/
├── product-images/ combo-images/          suben a Cloudinary (storage/)
├── taxation/{taxes,product-taxes}/
├── pricing/{product-pricing,combo-pricing,calculation}/
├── discounts/{discount,discount-product-target,discount-combo-target}/
├── metrics/                                grpc_messages_total, grpc_message_duration_seconds
└── main.ts                                 bootstrap: gRPC + HTTP (/health, /metrics) — sin cliente NATS
```

## Variables de entorno

| Variable | Uso |
|---|---|
| `PRODUCTS_GRPC_URL` | bind del servidor gRPC (`0.0.0.0:50052` en Docker) |
| `POSTGRES_*` | base propia (`waiona_products`) |
| `CLOUDINARY_CLOUD_NAME` / `CLOUDINARY_API_KEY` / `CLOUDINARY_API_SECRET` | storage de imágenes |

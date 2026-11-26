# 🛒# E-Commerce Platform API

The backend API for a multi-vendor online store. Customers browse products, fill a cart and place one order, and the API splits that order by vendor so each vendor fulfils only its own items.

Built with ASP.NET Core 8, Entity Framework Core and SQL Server. The Angular frontend lives in a separate repository.

## Features

- **Products:** list all products, filter by category, view one product, add and update products.
- **Cart:** add, update and remove items; view or clear a customer's cart.
- **Customers:** create and update customers, look one up by email, view a profile, and save favourite products.
- **Orders:** create an order from the cart or directly. Each order is split into one sub-order per vendor, and vendors can list their own sub-orders.

## Tech stack

| Area | Technology |
|---|---|
| Runtime | .NET 8, ASP.NET Core Web API |
| Database | SQL Server, Entity Framework Core 8.0.23 |
| User model | ASP.NET Core Identity 8.0.23 (`IdentityUser`) |
| API docs | Swashbuckle (Swagger) 6.6.2 |

## Project structure

```
E-commerce-App-Web/
├── Controllers/     # Product, Cart, Customer, Order endpoints
├── Services/        # OrderService (per-vendor grouping), CartItemMapper, ShippingService
├── Repositories/    # Data access (interfaces in IRepositories/)
├── Models/          # Entities: users, products, orders, inventory
├── DTO/             # Request/response shapes
├── Migrations/      # EF Core migrations
└── ContextOfEntities.cs
```

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server (Express, Developer or LocalDB), or SQL Server in Docker
- The EF Core CLI: `dotnet tool install --global dotnet-ef`

## Getting started

1. **Clone the repository**

   ```bash
   git clone https://github.com/MTM2025MT/E-commerce-App-Web-Back-end.git
   cd E-commerce-App-Web-Back-end/E-commerce-App-Web
   ```

2. **Set the connection string.** `appsettings.json` points to a local server named `MO_TALAL`. Change `ConnectionStrings:DefaultConnection` to your own server, for example:

   ```
   Data Source=localhost;Initial Catalog=E-commerce;Integrated Security=True;Encrypt=False
   ```

3. **Create the database**

   ```bash
   dotnet ef database update
   ```

4. **Run the API**

   ```bash
   dotnet run --launch-profile https
   ```

   Swagger UI opens at **https://localhost:7046/swagger**.

## Configuration

| Setting | Required | Description |
|---|---|---|
| `ConnectionStrings:DefaultConnection` | Yes | SQL Server connection string |

No other settings or secrets are needed.

## Using the API

| Area | Endpoints |
|---|---|
| Products | `GET /api/Product/GetAllProducts` · `GET /api/Product/{id}` · `GET /api/Product/{category}` · `POST /api/Product/AddProduct` · `PUT /api/Product/UpdateProduct/{id}` |
| Cart | `GET /api/Cart/{customerId}` · `GET /api/Cart/{customerId}/products/{productId}` · `POST /api/Cart/items` · `PUT /api/Cart/{customerId}/products/{productId}` · `DELETE /api/Cart/{customerId}/products/{productId}` · `DELETE /api/Cart/{customerId}` |
| Customers | `GET /api/Customer/by-email` · `GET /api/Customer/{id}` · `GET /api/Customer/{id}/profile` · `POST /api/Customer` · `PUT /api/Customer/{id}` · `POST /api/Customer/{id}/favorites/{productId}` |
| Orders | `POST /api/Order/create-from-cart?customerId=` · `POST /api/Order/create-order` · `GET /api/Order/{orderId}` · `GET /api/Order/customer/{customerId}` · `GET /api/Order/vendor/{vendorId}/suborders` |

A typical flow: create a customer → add products to the cart → `POST /api/Order/create-from-cart` → check the vendor sub-orders.

Authentication is not implemented yet. The user model is based on `IdentityUser` so it can be added later.

<!--
## Screenshots

![Swagger UI](docs/swagger.png)
-->

## Tests

There are no automated tests yet. Use Swagger UI to try the endpoints.

## Design notes

- **One order, many vendors.** An order is split into `Order → SubOrder → ProductOfOrder`: one sub-order per vendor. The customer checks out once, and each vendor sees only its part.
- **Table-per-concrete-type users.** `ApplicationUser` uses the TPC mapping strategy, so customers, vendors and employees each get their own table with only their own columns.
- **Order history is protected.** Deleting a product is restricted while orders reference it (`DeleteBehavior.Restrict`). Deleting a sub-order removes its line items (`DeleteBehavior.Cascade`).
- **Thin controllers.** Controllers call `IOrderService` and the repositories; grouping cart items by vendor lives in `OrderService`.

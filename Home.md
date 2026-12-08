# BlazorShop

BlazorShop is an e-commerce project built with .NET 10, Blazor Interactive Server, and MudBlazor. It has a customer-facing storefront and a separate back office. Its data model draws on PrestaShop concepts such as shops, product combinations, localized catalog entries, and cart rules.

## Project structure

| Project | Responsibility |
| --- | --- |
| `Blazor.Eshop` | Storefront, including catalog navigation, product details, language selection, and the shopping cart. |
| `Blazor.Shop.Admin` | Back office for shop administration and catalog management. |
| `Blazor.Shop.Model` | EF Core database models, application-level entities, and database dialect configuration. |
| `Blazor.Shop.Services` | Service interfaces and implementations for products, categories, shops, carts, and other shop data. |

The storefront and back office are separate startup projects. Start with the relevant project's `Program.cs` when tracing dependency injection, configuration, or authentication.

## Run locally

1. Install the .NET 10 SDK and prepare a development database for the provider you intend to use.
2. Open the BlazorShop solution in Visual Studio or run `dotnet restore` from the directory containing the solution.
3. Review the startup project's `Program.cs` and `appsettings*.json` for the expected connection-string and provider settings. Set the development connection string through user secrets or environment variables.
4. Initialize a development schema using the project’s setup process for that provider. If you are importing PrestaShop data, verify the shop, language, category, and product records before opening the storefront.
5. From the solution directory, run the storefront or the back office in its own terminal.

   ```bash
   dotnet run --project Blazor.Eshop
   dotnet run --project Blazor.Shop.Admin
   ```

6. Open the URL printed by the application. In the storefront, check that a product appears in the expected language and shop, then add it to the cart and refresh the page to verify that the cart persists for the same session.

## Database providers

The project has worked with MySQL (Pomelo), SQL Server, PostgreSQL (Npgsql), and Oracle. Each running application should register the EF Core provider that matches its connection string and `DbDialectOptions` configuration. Verify migration and seed scripts against the selected database, especially schema names, quoted identifiers, timestamp defaults, and generated keys.

Use `IDbContextFactory<EshopContext>` to create a context per service operation. In an Interactive Server circuit, multiple components can trigger overlapping operations, so sharing a single context across those components can lead to concurrent-operation errors.

## Catalog and localization

Products and categories use shop-specific and language-specific data. Start with the active shop and language when investigating missing catalog entries or unexpected product names. Product detail pages can show images and localized tabs alongside the default **Description** tab.

The storefront has used Slovak (`sk`), Czech (`cs`), and English (`en`). Check the storefront’s localization registration for the current supported cultures and default language.

## Shopping cart

The storefront identifies a cart by **session ID and shop ID**. The layout initializes the shop session before cart components query the service. A cart line can distinguish the product, product attribute, customization, and delivery address. Two rows for the same product can therefore represent different items.

`CartService.GetCartFromSession` loads the cart and its associated products and rules. In the current service example, `UpdateAsync` takes the complete product and cart-rule collections. When using it to change a single line, reload the cart first and preserve the other lines and rules. An empty collection clears the corresponding records.



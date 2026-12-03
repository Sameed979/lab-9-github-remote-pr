# Lab 9: Product Management System — ASP.NET Core MVC
- **Submitted by:** Sameed Mahmood (Roll Number: 23-ST-R-031)
- **Submitted to:** Umer Hayyat
- **Reference Video:** https://www.youtube.com/watch?v=R0g0CKz-uiU

## Overview
Built a Product Management System using the **ASP.NET Core MVC (Model-View-Controller)** architecture with SQL Server database integration.

## Key Components
- **Models (`Models/Product.cs`):** Domain entity with DataAnnotations validation attributes.
- **Data Layer (`Data/ProductRepository.cs`):** Handles SQL Server CRUD queries using `SqlConnection` and registered in `Program.cs`.
- **Controller (`Controllers/ProductsController.cs`):** Implements `Index`, `Create`, `Edit`, and `Delete` action methods (`[HttpGet]` and `[HttpPost]`).
- **Views (`Views/Products/`):** Strongly-typed Razor views (`Index.cshtml`, `Create.cshtml`, `Edit.cshtml`, `Delete.cshtml`) bound to `Product` models.

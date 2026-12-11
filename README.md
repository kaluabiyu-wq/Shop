# Shop

A full-stack online store for clothing, accessories, and handcrafted Ethiopian style. Shop pairs an ASP.NET Core Web API with a React single-page client, backed by PostgreSQL. Prices are shown in Ethiopian Birr (ETB), and the storefront supports multiple interface languages.


## Overview

Shop lets customers browse a product catalog, narrow it down with search, category, and stock filters, save items for later, compare products side by side, and manage a shopping cart. The API owns all business rules and data access, and the client is a thin, fast interface on top of it.

## Features

- **Product catalog** with product images, categories, prices in ETB, and a live item count
- **Search and filtering** by keyword, category, and an "In stock only" toggle
- **Sorting** of results, including newest first
- **Stock awareness**: out-of-stock items are clearly labeled and cannot be added to the cart
- **Saved items** (wishlist) with a one-tap heart control on every product card
- **Product comparison** across selected items
- **Shopping cart** with a live item badge in the header
- **Authentication**: sign up and log in
- **Language selector** in the header for localized UI text
- **Help section** for customer guidance
- **Responsive layout** with a clean, card-based design

## Tech Stack

| Layer    | Technology                                   |
| -------- | -------------------------------------------- |
| Backend  | ASP.NET Core 8 Web API, C#                   |
| Data     | Entity Framework Core, PostgreSQL            |
| Frontend | React 18, Vite                               |
| Tooling  | Git, GitHub, npm, .NET CLI                   |

## Architecture

The solution is split into two independently runnable applications:

```
Shop/
├── Shop.Api/     # ASP.NET Core Web API (controllers, services, EF Core, migrations)
├── client/       # React 18 + Vite single-page application
├── docs/         # Screenshots and supporting documentation
└── README.md
```

The React client talks to the API over HTTP and JSON. The API validates requests, applies business rules, and uses Entity Framework Core to read and write PostgreSQL, so the database schema is managed through code-first migrations.

> If your folder names differ from the layout above, adjust this section to match the repository.

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) 18 or later
- [PostgreSQL](https://www.postgresql.org/download/) 14 or later

### 1. Clone the repository

```bash
git clone https://github.com/kaluabiyu-wq/Shop.git
cd Shop
```



Never commit real credentials. Prefer `dotnet user-secrets` or environment variables for local secrets.

### 2. Run the API

```bash
cd Shop.Api
dotnet restore
dotnet ef database update
dotnet run
```

The API starts on the URL printed in the console. If Swagger is enabled, the interactive API documentation is available at `/swagger`.

### 3. Run the client

In a second terminal:

```bash
cd client
npm install
npm run dev
```

Open the local address printed by Vite (typically `http://localhost:5173`).

## Configuration

| Setting                          | Where                          | Purpose                          |
| -------------------------------- | ------------------------------ | -------------------------------- |
| `ConnectionStrings:DefaultConnection` | `Shop.Api/appsettings*.json` | PostgreSQL connection string     |
| `VITE_API_URL`                   | `client/.env`                  | Base URL of the running API      |

## Roadmap

- Checkout and order history
- Payment integration for local payment providers
- Admin dashboard for managing products and inventory
- Product reviews and ratings
- Automated tests for the API and client

## Author

**Kalu Abiyu**
Full-stack developer (.NET and Angular), based in Addis Ababa, Ethiopia.

- GitHub: [@kaluabiyu-wq](https://github.com/kaluabiyu-wq)
- LinkedIn: [linkedin.com/in/kalu-abiyu](https://www.linkedin.com/in/kalu-abiyu)

Designed and built by Kalu Abiyu.

# Skinet | Full-Stack E-Commerce Platform

Skinet is a full-stack e-commerce web application designed to provide a complete online shopping experience. Users can browse products, explore different categories and brands, manage their shopping carts, place orders, and complete payments securely.

The platform is built using **ASP.NET Core Web API** and **Angular**, following a structured architecture that separates application responsibilities and makes the system easier to maintain and extend.

## Key Features

### Customer Features
- **Product Catalog:** Browse products and filter them by brand, type, and other criteria.
- **Product Details:** View product information, descriptions, and prices.
- **Shopping Cart:** Add, remove, and update products in the shopping cart.
- **User Authentication:** Register, log in, and manage authenticated sessions.
- **Checkout:** Select delivery information and proceed with the checkout process.
- **Online Payments:** Process payments through Stripe integration.
- **Order Management:** Place orders and track their payment and order status.

### Administration Features
- **Product Management:** Manage products and their information.
- **Order Management:** View and manage customer orders.
- **Role-Based Authorization:** Restrict administrative functionality to authorized users.

### Technical Features
- RESTful API development using ASP.NET Core.
- Entity Framework Core for database access and management.
- Repository and Specification patterns for organized data access.
- Redis for caching and shopping cart storage.
- SignalR for real-time communication.
- Stripe integration for payment processing.
- JWT-based authentication and role-based authorization.

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | ASP.NET Core Web API (.NET 8) |
| Frontend | Angular |
| Database | SQL Server |
| ORM | Entity Framework Core |
| Caching | Redis |
| Real-Time Communication | SignalR |
| Authentication | ASP.NET Core Identity, JWT |
| Payment Gateway | Stripe |
| Version Control | Git & GitHub |

## Getting Started

Follow these instructions to download and run the project on your local machine.

### 1. Prerequisites

Make sure you have installed:

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js (LTS)](https://nodejs.org/)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
- [Redis](https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/)
- [Git](https://git-scm.com/)
- [Stripe CLI](https://docs.stripe.com/stripe-cli) (optional, required for local webhook testing)

### 2. Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/Mohammed-Araby-7/skinet.git

cd skinet
```

### 3. Configure the Database

Make sure SQL Server is running.

Configure the database connection string in your local API configuration.

Example:

```json
{
  "ConnectionStrings": {
    "MyConn": "Server=.;Database=SkinetDB;Integrated Security=True;TrustServerCertificate=True"
  }
}
```

The connection string must match the configuration key expected by the application.

### 4. Configure Redis

Skinet uses Redis for caching and shopping cart management.

Make sure Redis is running and configure its connection string in the API settings.

For a local Redis instance, the connection string is typically:

```text
localhost:6379
```

### 5. Configure Stripe (Optional)

To test online payments, you need a Stripe account.

Create a Stripe account and obtain your test API keys from the Stripe Dashboard.

Add the following configuration to your local API settings:

```json
{
  "StripeSettings": {
    "PublishableKey": "pk_test_REPLACE_ME",
    "SecretKey": "sk_test_REPLACE_ME",
    "WhSecret": "whsec_REPLACE_ME"
  }
}
```

Replace the placeholder values with your actual Stripe test credentials.

**Important:** Never commit your Stripe secret key or webhook signing secret to GitHub.

### 6. Restore Backend Dependencies

From the project root directory, run:

```bash
dotnet restore
```

This command restores all required NuGet packages.

### 7. Run Database Migrations

Make sure your database is available, then apply the existing Entity Framework Core migrations using the project's configured migrations and startup projects.

This creates or updates the required database schema.

### 8. Start the Backend API

Navigate to the API directory:

```bash
cd API
```

Run the application:

```bash
dotnet run
```

The backend API will be available at:

```text
https://localhost:5001
```

### 9. Install Frontend Dependencies

Open a new terminal from the project root directory:

```bash
cd client
```

Install the required npm packages:

```bash
npm install
```

### 10. Configure HTTPS for Angular (If Required)

The Angular development environment may require a locally trusted SSL certificate.

Install [mkcert](https://github.com/FiloSottile/mkcert), then run:

```bash
mkcert -install
```

From the client directory, create the SSL folder and generate the certificate:

```bash
mkdir ssl

cd ssl

mkcert localhost
```

Make sure the generated certificate filenames match the paths configured in the Angular development configuration.

### 11. Start the Angular Application

Navigate to the client directory and run:

```bash
ng serve
```

The frontend will be available at:

```text
https://localhost:4200
```

## Stripe Webhook Configuration

To test Stripe payment events locally, you need to configure the Stripe CLI.

Authenticate your Stripe account:

```bash
stripe login
```

Start listening for Stripe payment events and forward them to the local API:

```bash
stripe listen --forward-to https://localhost:5001/api/payments/webhook -e payment_intent.succeeded
```

The Stripe CLI will generate a webhook signing secret beginning with `whsec_`.

Copy this value into your local API configuration under:

```json
"WhSecret": "whsec_YOUR_WEBHOOK_SECRET"
```

Keep the Stripe CLI listener running while testing payments.

## Running the Complete Application

You need two separate terminal windows.

**Terminal 1: Backend API**

```bash
cd API
dotnet run
```

**Terminal 2: Angular Frontend**

```bash
cd client
ng serve
```

Once both applications are running, open your browser:

**https://localhost:4200**

Make sure SQL Server and Redis are running before starting the backend.

## Project Architecture

The application follows a layered approach to separate responsibilities:

- **API:** Handles HTTP requests, controllers, authentication, and application configuration.
- **Core:** Contains domain entities, interfaces, and business-related abstractions.
- **Infrastructure:** Handles database operations, repositories, external services, and data persistence.
- **Client:** Contains the Angular frontend, user interface, and communication with the backend API.

This separation improves maintainability, testability, and scalability.

## Author

**Mohamed Araby**

- GitHub: [Mohammed-Araby-7](https://github.com/Mohammed-Araby-7)
- LinkedIn: [Mohamed Araby](https://www.linkedin.com/in/mohamed-araby7/)

---

*Skinet is a learning and development project demonstrating full-stack web development, modern backend architecture, database management, authentication, real-time communication, and payment integration.*

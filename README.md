Skinet
A full-stack e-commerce application built with ASP.NET Core Web API, Angular, Entity Framework Core, SQL Server, and Redis.

The application includes product browsing, shopping-cart management, user authentication, order processing, and Stripe payment integration.
Live Demo
Open the deployed Skinet application
Tech Stack
- Backend: ASP.NET Core Web API (.NET 8)
- Frontend: Angular
- Database: SQL Server
- ORM: Entity Framework Core
- Caching and cart storage: Redis
- Real-time communication: SignalR
- Payments: Stripe
- Deployment: Microsoft Azure
Prerequisites
Install the following before running the project:
1. .NET 8 SDK
2. Node.js (LTS) and npm
3. SQL Server
4. Redis
5. Git
6. Stripe CLI (only if you want to test Stripe webhooks)
Clone the Repository
git clone https://github.com/Mohammed-Araby-7/skinet.git
cd skinet
Backend Setup
1. Configure the database
Configure the SQL Server connection string in the API configuration.

Example:
{
  "ConnectionStrings": {
    "MyConn": "Server=.;Database=SkinetDB;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
Use the connection-string key expected by the project configuration. Keep machine-specific credentials and production secrets out of source control.
2. Configure Redis
The application uses Redis for caching and shopping-cart data.

Make sure Redis is running and configure the Redis connection string in the API settings. For a local Redis instance, the address is commonly:
localhost:6379
3. Configure Stripe (optional)
Most application features can be explored without completing a Stripe payment. To test payments, create a Stripe account and add your test keys to your local configuration.

Example configuration:
{
  "StripeSettings": {
    "PublishableKey": "pk_test_REPLACE_ME",
    "SecretKey": "sk_test_REPLACE_ME",
    "WhSecret": "whsec_REPLACE_ME"
  }
}
Do not commit real Stripe keys or webhook secrets. Use user secrets or an ignored local settings file.
4. Restore and run the API
From the solution directory:
dotnet restore
Then run the API:
cd API
dotnet run
The API is configured to run locally at:
https://localhost:5001
http://localhost:5000
Apply any pending Entity Framework Core migrations using the project's configured DbContext and migrations project before running against a new database.
Frontend Setup
Open another terminal from the repository root:
cd client
npm install
Start the Angular development server:
ng serve
The Angular application is available at:
https://localhost:4200
If the local frontend configuration requires an HTTPS certificate, generate and trust a local certificate with mkcert:
# Install the local certificate authority (once per machine)
mkcert -install

# From the client directory
mkdir ssl
cd ssl
mkcert localhost
Make sure the generated certificate filenames match the paths configured by the Angular development server.
Stripe Webhook Setup
To receive Stripe events locally, install the Stripe CLI and authenticate:
stripe login
Forward successful payment events to the local API:
stripe listen --forward-to https://localhost:5001/api/payments/webhook -e payment_intent.succeeded
The Stripe CLI prints a webhook signing secret beginning with whsec_. Add that value to the local StripeSettings:WhSecret configuration.

Keep the API running while the Stripe listener is active.
Run the Full Application
Run the backend and frontend in separate terminals.

Terminal 1 — API
cd API
dotnet run
Terminal 2 — Angular client
cd client
ng serve
Then open:

https://localhost:4200
Important Notes
- SQL Server and Redis must be running before starting the API.
- Local configuration files containing passwords, connection strings, API keys, or webhook secrets must not be committed.
- The exact Angular version and local database/Redis startup commands depend on the versions and services configured in your local environment.

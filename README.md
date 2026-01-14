# CashFlow API

A RESTful API for managing personal cash flow, including transactions (income and expenses), categories, and user authentication. Built with ASP.NET Core 7.0 and Entity Framework Core with SQL Server.

## 📋 Overview

CashFlow API is a backend service that provides comprehensive financial transaction management capabilities. It allows users to track income and expenses, categorize transactions, and maintain secure user accounts with password encryption.

## 🚀 Features

- **Transaction Management**: Create, read, update, and delete financial transactions (Lancamentos)
- **Category Organization**: Organize transactions with customizable categories
- **User Authentication**: Secure user registration and authentication with password hashing
- **Transaction-Category Relationships**: Associate multiple categories with each transaction
- **SQL Server Database**: Persistent data storage with Entity Framework Core
- **Swagger Documentation**: Interactive API documentation and testing interface

## 🛠️ Technology Stack

- **.NET 7.0**: Modern cross-platform framework
- **ASP.NET Core**: Web API framework
- **Entity Framework Core 7.0**: ORM for database operations
- **SQL Server**: Relational database
- **Swagger/OpenAPI**: API documentation
- **Newtonsoft.Json**: JSON serialization

## 📦 Dependencies

- Microsoft.EntityFrameworkCore.SqlServer (7.0.11)
- Microsoft.EntityFrameworkCore.Design (7.0.11)
- Microsoft.AspNetCore.Mvc.NewtonsoftJson (7.0.11)
- Swashbuckle.AspNetCore (6.5.0)

## 🔧 Setup and Installation

### Prerequisites

- .NET 7.0 SDK or later
- SQL Server (local or remote instance)
- Visual Studio 2022 or Visual Studio Code (optional)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/L30Gt/CashFlowApi.git
   cd CashFlowApi
   ```

2. **Configure the database connection**
   
   Update the connection string in `appsettings.json`:
   ```json
   {
     "ConnectionStrings": {
       "WebServer": "your-connection-string-here"
     }
   }
   ```

3. **Apply database migrations**
   
   Execute the SQL scripts in order:
   - `script01_TabelaLancamentos.sql`
   - `script02_TabelaCategorias.sql`
   - `script03_TabelaUsuarios.sql`
   - `script04_TabelaLancamentoCategorias.sql`

4. **Restore dependencies**
   ```bash
   dotnet restore
   ```

5. **Run the application**
   ```bash
   dotnet run
   ```

6. **Access Swagger UI**
   
   Navigate to: `https://localhost:{port}/swagger` (development environment)

## 📚 API Endpoints

### Lancamentos (Transactions)

Manage financial transactions (income and expenses).

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/Lancamentos/{id}` | Get a specific transaction by ID with user and category details |
| GET | `/Lancamentos/GetAll` | Get all transactions |
| POST | `/Lancamentos` | Create a new transaction |
| PUT | `/Lancamentos` | Update an existing transaction |
| DELETE | `/Lancamentos/{id}` | Delete a transaction by ID |

**Transaction Model:**
```json
{
  "id": 1,
  "tipoLancamento": 1,
  "descricao": "Monthly rent",
  "valor": 1200.00,
  "dataLancamento": "2023-11-10T00:00:00",
  "usuario": {},
  "lancamentoCategorias": []
}
```

**Transaction Types (TipoLancamento):**
- `1` - Despesa (Expense)
- `2` - Receita (Income)

### Categorias (Categories)

Manage transaction categories.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/Categorias/{id}` | Get a specific category by ID |
| GET | `/Categorias/GetAll` | Get all categories |
| POST | `/Categorias` | Create a new category |
| PUT | `/Categorias` | Update an existing category |
| DELETE | `/Categorias/{id}` | Delete a category by ID |

**Category Model:**
```json
{
  "id": 1,
  "nome": "Housing"
}
```

### Usuarios (Users)

Handle user registration, authentication, and management.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/Usuarios/Registrar` | Register a new user |
| POST | `/Usuarios/Autenticar` | Authenticate user and update last access |
| PUT | `/Usuarios/AlterarSenha` | Change user password |
| GET | `/Usuarios/GetAll` | Get all users |

**User Model (Registration):**
```json
{
  "username": "john_doe",
  "passwordString": "SecurePassword123"
}
```

**User Model (Authentication):**
```json
{
  "username": "john_doe",
  "passwordString": "SecurePassword123"
}
```

### LancamentoCategorias (Transaction-Category Relationships)

Associate categories with transactions.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/LancamentoCategorias` | Add a category to a transaction |
| GET | `/LancamentoCategorias/{id}` | Get all transactions for a specific category |
| GET | `/LancamentoCategorias/GetCategorias` | Get all categories |
| POST | `/LancamentoCategorias/DeleteLancamentoCategoria` | Remove a category from a transaction |

**Transaction-Category Model:**
```json
{
  "lancamentoId": 1,
  "categoriaId": 1
}
```

## 🗄️ Database Schema

The API uses the following main tables:

- **TB_LANCAMENTOS**: Stores financial transactions
- **TB_CATEGORIAS**: Stores category definitions
- **TB_USUARIOS**: Stores user accounts with encrypted passwords
- **TB_LANCAMENTOCATEGORIAS**: Junction table for many-to-many relationship between transactions and categories

## 🔐 Security

- Passwords are hashed using cryptographic functions (see `Utils/Criptografia.cs`)
- Password hashes and salts are stored separately
- Plain text passwords are never stored in the database
- HTTPS redirection is enabled

## 🌐 CORS and Configuration

The API is configured to:
- Use Newtonsoft.Json for serialization with reference loop handling
- Enable Swagger UI in development environment
- Support HTTPS redirection
- Use SQL Server for data persistence

## 📝 Example Usage

### Register a new user
```bash
POST /Usuarios/Registrar
Content-Type: application/json

{
  "username": "john_doe",
  "passwordString": "MySecurePassword123"
}
```

### Create a new transaction
```bash
POST /Lancamentos
Content-Type: application/json

{
  "tipoLancamento": 2,
  "descricao": "November Salary",
  "valor": 5000.00,
  "dataLancamento": "2023-11-25T00:00:00"
}
```

### Associate a category with a transaction
```bash
POST /LancamentoCategorias
Content-Type: application/json

{
  "lancamentoId": 1,
  "categoriaId": 1
}
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is available for use and modification.

## 👤 Author

**LeoGt** - [L30Gt](https://github.com/L30Gt)

## 📞 Support

For issues, questions, or contributions, please open an issue in the GitHub repository.

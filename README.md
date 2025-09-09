# SportsStore - ASP.NET Core E-commerce Application

A complete e-commerce application built with ASP.NET Core 8.0, following the workshop from "Pro ASP.NET Core" book.

## 🚀 Features

- **Product Catalog**: Browse products with pagination (4 products per page)
- **Professional UI**: Bootstrap 5.2.3 responsive design
- **Database Integration**: Entity Framework Core with SQLite
- **Repository Pattern**: Clean architecture with dependency injection
- **Custom Tag Helpers**: Reusable pagination component
- **Unit Testing**: xUnit and Moq framework setup

## 🛠 Technology Stack

- **Framework**: ASP.NET Core 8.0
- **Database**: Entity Framework Core with SQLite
- **UI**: Bootstrap 5.2.3, Razor Views
- **Testing**: xUnit, Moq
- **Package Management**: LibMan for client-side libraries

## 📋 Sample Data

The application includes 9 sample products across 3 categories:
- **Watersports**: Kayak, Lifejacket
- **Soccer**: Soccer Ball, Corner Flags, Stadium
- **Chess**: Thinking Cap, Unsteady Chair, Human Chess Board, Bling-Bling King

## 🏃‍♂️ How to Run

1. **Prerequisites**:
   - .NET 8.0 SDK
   - Git

2. **Clone and Run**:
   ```bash
   git clone <repository-url>
   cd ASP/SportsSln/SportsStore
   dotnet restore
   dotnet run
   ```

3. **Access the Application**:
   - Open your browser and navigate to: http://localhost:5000

## 🏗 Project Structure

```
SportsSln/
├── SportsStore/                 # Main web application
│   ├── Controllers/             # MVC Controllers
│   ├── Models/                  # Data models and repository
│   │   └── ViewModels/          # View-specific models
│   ├── Views/                   # Razor views and layouts
│   ├── Infrastructure/          # Custom tag helpers
│   └── wwwroot/                 # Static files (Bootstrap, etc.)
└── SportsStore.Tests/           # Unit test project
```

## 🎯 Key Components

### Models
- `Product`: Core product entity
- `StoreDbContext`: Entity Framework database context
- `IStoreRepository` & `EFStoreRepository`: Repository pattern implementation

### ViewModels
- `PagingInfo`: Pagination metadata
- `ProductsListViewModel`: Combined product list and pagination data

### Custom Components
- `PageLinkTagHelper`: Custom tag helper for generating pagination links

## 📊 Database

The application uses SQLite database with Entity Framework Core migrations. The database is automatically created and seeded with sample data on first run.

## 🧪 Testing

Unit tests are included for:
- Repository functionality
- Controller logic
- Pagination components
- Tag helper output

Run tests with:
```bash
cd SportsSln/SportsStore.Tests
dotnet test
```

## 🎨 UI Features

- **Responsive Design**: Bootstrap grid system
- **Product Cards**: Professional card layout with pricing badges
- **Pagination**: Styled navigation buttons
- **Two-Column Layout**: Sidebar and main content area
- **Dark Header**: Branded navigation bar

## 📈 Future Enhancements

This is the foundation for a complete e-commerce solution. Future chapters of the workshop will add:
- Shopping cart functionality
- User authentication and authorization
- Order processing and checkout
- Administration panel
- Product categories and filtering

## 📝 License

This project is for educational purposes, following the ASP.NET Core workshop tutorial.

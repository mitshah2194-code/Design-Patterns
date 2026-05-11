# Design-Patterns
# **Comprehensive Guide to Design Patterns in C# for ASP.NET Core**

---

## **Table of Contents**
1. [Introduction to Design Patterns](#introduction)
2. [Categories of Design Patterns](#categories)
3. [Creational Patterns](#creational)
4. [Structural Patterns](#structural)
5. [Behavioral Patterns](#behavioral)
6. [ASP.NET Core Integration](#aspnet-integration)
7. [Real-World Implementation](#real-world)
8. [Best Practices](#best-practices)

---

## **1. Introduction to Design Patterns** {#introduction}

### **What are Design Patterns?**
Design patterns are reusable solutions to common problems in software design. They represent best practices and provide a template for writing maintainable, scalable, and robust code.

### **Key Benefits**
- ✅ **Code Reusability**: Standardized solutions to recurring problems
- ✅ **Maintainability**: Makes code easier to understand and modify
- ✅ **Scalability**: Facilitates growth and changes without major refactoring
- ✅ **Team Communication**: Provides a common vocabulary for developers
- ✅ **Testing**: Promotes loose coupling, making unit testing easier

### **Gang of Four (GoF) Patterns**
The original 23 design patterns are categorized into 3 main types:
1. **Creational** - Object creation
2. **Structural** - Object composition
3. **Behavioral** - Object interaction and responsibility

---

## **2. Categories of Design Patterns** {#categories}

| Category | Purpose | Examples |
|----------|---------|----------|
| **Creational** | Deal with object creation mechanisms | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| **Structural** | Deal with object composition and relationships | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** | Deal with object communication and responsibility | Strategy, Observer, Command, State, Chain of Responsibility, Mediator, Memento, Template Method, Visitor, Interpreter |

---

## **3. Creational Patterns** {#creational}

### **3.1 Singleton Pattern**

#### **Theory**
The Singleton pattern ensures that a class has only one instance and provides a global point of access to it.

**When to use:**
- Database connections
- Logger instances
- Configuration managers
- Cache services

#### **Implementation in C#**

```csharp
// Traditional Singleton with Thread-Safety
public class DatabaseConnection
{
    private static DatabaseConnection _instance;
    private static readonly object _lock = new object();

    private DatabaseConnection()
    {
        Console.WriteLine("DatabaseConnection instantiated");
    }

    public static DatabaseConnection Instance
    {
        get
        {
            lock (_lock)
            {
                if (_instance == null)
                {
                    _instance = new DatabaseConnection();
                }
                return _instance;
            }
        }
    }

    public void Connect() => Console.WriteLine("Connected to Database");
}

// Usage
DatabaseConnection conn1 = DatabaseConnection.Instance;
DatabaseConnection conn2 = DatabaseConnection.Instance;
Console.WriteLine(ReferenceEquals(conn1, conn2)); // Output: True
```

#### **ASP.NET Core Implementation**

```csharp
// In Program.cs (Startup configuration)
builder.Services.AddSingleton<ILogger, Logger>();

// Logger interface and implementation
public interface ILogger
{
    void Log(string message);
}

public class Logger : ILogger
{
    private static int _instanceCount = 0;
    
    public Logger()
    {
        _instanceCount++;
        Console.WriteLine($"Logger instance #{_instanceCount} created");
    }

    public void Log(string message) => Console.WriteLine($"[LOG] {message}");
}

// Usage in Controller
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly ILogger _logger;
    
    public ProductsController(ILogger logger)
    {
        _logger = logger; // Same instance throughout app lifetime
    }

    [HttpGet]
    public IActionResult GetProducts()
    {
        _logger.Log("Fetching products");
        return Ok();
    }
}
```

#### **Advantages & Disadvantages**

| Advantages | Disadvantages |
|-----------|---------------|
| Single instance - memory efficient | Hard to test due to global state |
| Thread-safe implementation | Tightly coupled code |
| Global access point | Not suitable for multi-threaded scenarios easily |

---

### **3.2 Factory Pattern**

#### **Theory**
The Factory pattern defines an interface for creating objects, but lets subclasses decide which class to instantiate.

**When to use:**
- Creating different database drivers
- Creating different payment processors
- Creating different notification systems

#### **Implementation in C#**

```csharp
// Product interface
public interface IPaymentProcessor
{
    void ProcessPayment(decimal amount);
}

// Concrete implementations
public class CreditCardProcessor : IPaymentProcessor
{
    public void ProcessPayment(decimal amount)
        => Console.WriteLine($"Processing ${amount} via Credit Card");
}

public class PayPalProcessor : IPaymentProcessor
{
    public void ProcessPayment(decimal amount)
        => Console.WriteLine($"Processing ${amount} via PayPal");
}

public class StripeProcessor : IPaymentProcessor
{
    public void ProcessPayment(decimal amount)
        => Console.WriteLine($"Processing ${amount} via Stripe");
}

// Factory class
public class PaymentProcessorFactory
{
    public static IPaymentProcessor CreateProcessor(PaymentMethod method)
    {
        return method switch
        {
            PaymentMethod.CreditCard => new CreditCardProcessor(),
            PaymentMethod.PayPal => new PayPalProcessor(),
            PaymentMethod.Stripe => new StripeProcessor(),
            _ => throw new ArgumentException("Unknown payment method")
        };
    }
}

// Enum for payment methods
public enum PaymentMethod
{
    CreditCard,
    PayPal,
    Stripe
}

// Usage
var processor = PaymentProcessorFactory.CreateProcessor(PaymentMethod.Stripe);
processor.ProcessPayment(99.99m);
```

#### **ASP.NET Core Implementation with Dependency Injection**

```csharp
// In Program.cs
builder.Services.AddScoped<PaymentProcessorFactory>();

// Factory implementation
public class PaymentProcessorFactory
{
    private readonly IServiceProvider _serviceProvider;

    public PaymentProcessorFactory(IServiceProvider serviceProvider)
        => _serviceProvider = serviceProvider;

    public IPaymentProcessor CreateProcessor(PaymentMethod method)
    {
        return method switch
        {
            PaymentMethod.CreditCard => _serviceProvider.GetRequiredService<CreditCardProcessor>(),
            PaymentMethod.PayPal => _serviceProvider.GetRequiredService<PayPalProcessor>(),
            PaymentMethod.Stripe => _serviceProvider.GetRequiredService<StripeProcessor>(),
            _ => throw new ArgumentException("Unknown payment method")
        };
    }
}

// Controller usage
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly PaymentProcessorFactory _factory;

    public OrdersController(PaymentProcessorFactory factory) => _factory = factory;

    [HttpPost("checkout")]
    public IActionResult Checkout([FromBody] CheckoutRequest request)
    {
        var processor = _factory.CreateProcessor(request.PaymentMethod);
        processor.ProcessPayment(request.Amount);
        return Ok("Payment processed successfully");
    }
}

public class CheckoutRequest
{
    public decimal Amount { get; set; }
    public PaymentMethod PaymentMethod { get; set; }
}
```

#### **Advantages & Disadvantages**

| Advantages | Disadvantages |
|-----------|---------------|
| Decouples client from concrete classes | Adds extra classes and complexity |
| Easy to extend with new types | Factory class can become complex |
| Follows Open/Closed principle | Can be overkill for simple scenarios |

---

### **3.3 Builder Pattern**

#### **Theory**
The Builder pattern separates the construction of a complex object from its representation, allowing step-by-step construction.

**When to use:**
- Creating complex objects with many optional parameters
- Objects with fluent configuration
- SQL query builders

#### **Implementation in C#**

```csharp
// Product class
public class HttpRequest
{
    public string Url { get; set; }
    public string Method { get; set; }
    public Dictionary<string, string> Headers { get; set; }
    public Dictionary<string, string> QueryParams { get; set; }
    public string Body { get; set; }
    public int Timeout { get; set; }
}

// Builder class
public class HttpRequestBuilder
{
    private readonly HttpRequest _request = new();

    public HttpRequestBuilder WithUrl(string url)
    {
        _request.Url = url;
        return this;
    }

    public HttpRequestBuilder WithMethod(string method)
    {
        _request.Method = method;
        return this;
    }

    public HttpRequestBuilder WithHeader(string key, string value)
    {
        _request.Headers ??= new();
        _request.Headers[key] = value;
        return this;
    }

    public HttpRequestBuilder WithQueryParam(string key, string value)
    {
        _request.QueryParams ??= new();
        _request.QueryParams[key] = value;
        return this;
    }

    public HttpRequestBuilder WithBody(string body)
    {
        _request.Body = body;
        return this;
    }

    public HttpRequestBuilder WithTimeout(int milliseconds)
    {
        _request.Timeout = milliseconds;
        return this;
    }

    public HttpRequest Build()
    {
        if (string.IsNullOrEmpty(_request.Url))
            throw new InvalidOperationException("URL is required");
        
        _request.Method ??= "GET";
        _request.Timeout = _request.Timeout == 0 ? 30000 : _request.Timeout;
        
        return _request;
    }
}

// Usage
var request = new HttpRequestBuilder()
    .WithUrl("https://api.example.com/products")
    .WithMethod("POST")
    .WithHeader("Authorization", "Bearer token123")
    .WithHeader("Content-Type", "application/json")
    .WithBody("{\"name\": \"Product\"}")
    .WithTimeout(5000)
    .Build();
```

#### **ASP.NET Core Implementation for Configuration**

```csharp
// Database configuration builder
public class DatabaseConnectionBuilder
{
    private string _server;
    private string _database;
    private string _userId;
    private string _password;
    private int _timeout = 30;

    public DatabaseConnectionBuilder Server(string server)
    {
        _server = server;
        return this;
    }

    public DatabaseConnectionBuilder Database(string database)
    {
        _database = database;
        return this;
    }

    public DatabaseConnectionBuilder Credentials(string userId, string password)
    {
        _userId = userId;
        _password = password;
        return this;
    }

    public DatabaseConnectionBuilder Timeout(int seconds)
    {
        _timeout = seconds;
        return this;
    }

    public string BuildConnectionString()
    {
        if (string.IsNullOrEmpty(_server) || string.IsNullOrEmpty(_database))
            throw new InvalidOperationException("Server and Database are required");

        return $"Server={_server};Database={_database};User Id={_userId};Password={_password};Connection Timeout={_timeout};";
    }
}

// Usage in Program.cs
var connectionString = new DatabaseConnectionBuilder()
    .Server("localhost")
    .Database("MyAppDb")
    .Credentials("sa", "password123")
    .Timeout(60)
    .BuildConnectionString();

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));
```

#### **Advantages & Disadvantages**

| Advantages | Disadvantages |
|-----------|---------------|
| Readable and fluent syntax | More code to write |
| Flexibility in object creation | Can be slower for simple objects |
| Clear step-by-step construction | May complicate the code |

---

## **4. Structural Patterns** {#structural}

### **4.1 Repository Pattern**

#### **Theory**
The Repository pattern abstracts the data layer, providing a collection-like interface for accessing domain objects.

**When to use:**
- Decoupling business logic from data access
- Supporting multiple data sources
- Facilitating unit testing

#### **Implementation in C#**

```csharp
// Entity class
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
}

// Repository interface
public interface IRepository<T> where T : class
{
    Task<T> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<IEnumerable<T>> FindAsync(Func<T, bool> predicate);
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
    Task SaveChangesAsync();
}

// Generic repository implementation
public class GenericRepository<T> : IRepository<T> where T : class
{
    protected readonly AppDbContext _context;
    protected readonly DbSet<T> _dbSet;

    public GenericRepository(AppDbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }

    public async Task<T> GetByIdAsync(int id)
        => await _dbSet.FindAsync(id);

    public async Task<IEnumerable<T>> GetAllAsync()
        => await _dbSet.ToListAsync();

    public async Task<IEnumerable<T>> FindAsync(Func<T, bool> predicate)
        => await Task.FromResult(_dbSet.Where(predicate).ToList());

    public async Task AddAsync(T entity)
    {
        await _dbSet.AddAsync(entity);
        await SaveChangesAsync();
    }

    public async Task UpdateAsync(T entity)
    {
        _dbSet.Update(entity);
        await SaveChangesAsync();
    }

    public async Task DeleteAsync(int id)
    {
        var entity = await GetByIdAsync(id);
        if (entity != null)
        {
            _dbSet.Remove(entity);
            await SaveChangesAsync();
        }
    }

    public async Task SaveChangesAsync()
        => await _context.SaveChangesAsync();
}

// Specialized repository for Product
public interface IProductRepository : IRepository<Product>
{
    Task<IEnumerable<Product>> GetByPriceRangeAsync(decimal minPrice, decimal maxPrice);
    Task<IEnumerable<Product>> GetLowStockProductsAsync(int threshold);
}

public class ProductRepository : GenericRepository<Product>, IProductRepository
{
    public ProductRepository(AppDbContext context) : base(context) { }

    public async Task<IEnumerable<Product>> GetByPriceRangeAsync(decimal minPrice, decimal maxPrice)
        => await _dbSet
            .Where(p => p.Price >= minPrice && p.Price <= maxPrice)
            .ToListAsync();

    public async Task<IEnumerable<Product>> GetLowStockProductsAsync(int threshold)
        => await _dbSet
            .Where(p => p.StockQuantity < threshold)
            .ToListAsync();
}

// ASP.NET Core registration
// In Program.cs
builder.Services.AddScoped<IProductRepository, ProductRepository>();

// Controller usage
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductRepository _repository;

    public ProductsController(IProductRepository repository)
        => _repository = repository;

    [HttpGet("{id}")]
    public async Task<IActionResult> GetProduct(int id)
    {
        var product = await _repository.GetByIdAsync(id);
        if (product == null)
            return NotFound();
        return Ok(product);
    }

    [HttpPost]
    public async Task<IActionResult> CreateProduct([FromBody] Product product)
    {
        await _repository.AddAsync(product);
        return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);
    }

    [HttpGet("price-range")]
    public async Task<IActionResult> GetByPriceRange(decimal min, decimal max)
    {
        var products = await _repository.GetByPriceRangeAsync(min, max);
        return Ok(products);
    }
}
```

#### **Advantages & Disadvantages**

| Advantages | Disadvantages |
|-----------|---------------|
| Decouples business logic from data access | Additional abstraction layer |
| Easy to unit test (mock repository) | Can be overkill for simple scenarios |
| Supports multiple data sources | Performance overhead possible |
| Centralized data access logic | Extra classes to maintain |

---

### **4.2 Decorator Pattern**

#### **Theory**
The Decorator pattern attaches additional responsibilities to an object dynamically, providing a flexible alternative to subclassing.

**When to use:**
- Adding logging to methods
- Adding caching to methods
- Adding validation to methods
- Middleware in ASP.NET Core

#### **Implementation in C#**

```csharp
// Component interface
public interface IOrderService
{
    Task<Order> CreateOrderAsync(OrderRequest request);
}

// Concrete component
public class OrderService : IOrderService
{
    private readonly IRepository<Order> _repository;

    public OrderService(IRepository<Order> repository)
        => _repository = repository;

    public async Task<Order> CreateOrderAsync(OrderRequest request)
    {
        var order = new Order
        {
            CustomerId = request.CustomerId,
            TotalAmount = request.TotalAmount,
            CreatedDate = DateTime.UtcNow,
            Status = OrderStatus.Pending
        };

        await _repository.AddAsync(order);
        return order;
    }
}

// Decorator 1: Logging
public class LoggingOrderServiceDecorator : IOrderService
{
    private readonly IOrderService _innerService;
    private readonly ILogger<LoggingOrderServiceDecorator> _logger;

    public LoggingOrderServiceDecorator(
        IOrderService innerService,
        ILogger<LoggingOrderServiceDecorator> logger)
    {
        _innerService = innerService;
        _logger = logger;
    }

    public async Task<Order> CreateOrderAsync(OrderRequest request)
    {
        _logger.LogInformation($"Creating order for customer {request.CustomerId}");
        
        try
        {
            var order = await _innerService.CreateOrderAsync(request);
            _logger.LogInformation($"Order created successfully with ID {order.Id}");
            return order;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error creating order");
            throw;
        }
    }
}

// Decorator 2: Validation
public class ValidationOrderServiceDecorator : IOrderService
{
    private readonly IOrderService _innerService;

    public ValidationOrderServiceDecorator(IOrderService innerService)
        => _innerService = innerService;

    public async Task<Order> CreateOrderAsync(OrderRequest request)
    {
        if (request.CustomerId <= 0)
            throw new ArgumentException("Invalid customer ID");

        if (request.TotalAmount <= 0)
            throw new ArgumentException("Order amount must be positive");

        return await _innerService.CreateOrderAsync(request);
    }
}

// Decorator 3: Caching
public class CachingOrderServiceDecorator : IOrderService
{
    private readonly IOrderService _innerService;
    private readonly IMemoryCache _cache;

    public CachingOrderServiceDecorator(
        IOrderService innerService,
        IMemoryCache cache)
    {
        _innerService = innerService;
        _cache = cache;
    }

    public async Task<Order> CreateOrderAsync(OrderRequest request)
    {
        var cacheKey = $"order_{request.CustomerId}";
        
        if (_cache.TryGetValue(cacheKey, out Order cachedOrder))
            return cachedOrder;

        var order = await _innerService.CreateOrderAsync(request);
        
        _cache.Set(cacheKey, order, TimeSpan.FromMinutes(5));
        
        return order;
    }
}

// ASP.NET Core registration with decorators
// In Program.cs
builder.Services.AddMemoryCache();
builder.Services.AddScoped<OrderService>();
builder.Services.AddScoped<IOrderService>(provider =>
{
    var baseService = provider.GetRequiredService<OrderService>();
    
    // Wrap with decorators in order
    IOrderService decorated = baseService;
    decorated = new ValidationOrderServiceDecorator(decorated);
    decorated = new LoggingOrderServiceDecorator(
        decorated,
        provider.GetRequiredService<ILogger<LoggingOrderServiceDecorator>>());
    decorated = new CachingOrderServiceDecorator(
        decorated,
        provider.GetRequiredService<IMemoryCache>());
    
    return decorated;
});

// Usage in controller
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;

    public OrdersController(IOrderService orderService)
        => _orderService = orderService;

    [HttpPost]
    public async Task<IActionResult> CreateOrder([FromBody] OrderRequest request)
    {
        var order = await _orderService.CreateOrderAsync(request);
        return CreatedAtAction(nameof(GetOrder), new { id = order.Id }, order);
    }
}

// Supporting classes
public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public decimal TotalAmount { get; set; }
    public DateTime CreatedDate { get; set; }
    public OrderStatus Status { get; set; }
}

public class OrderRequest
{
    public int CustomerId { get; set; }
    public decimal TotalAmount { get; set; }
}

public enum OrderStatus
{
    Pending,
    Confirmed,
    Shipped,
    Delivered,
    Cancelled
}
```

#### **Advantages & Disadvantages**

| Advantages | Disadvantages |
|-----------|---------------|
| Flexible and dynamic enhancement | Complex to understand |
| Single Responsibility principle | Decorator order matters |
| Reusable decorators | Performance overhead |
| Can combine multiple decorators | Harder to debug |

---

### **4.3 Facade Pattern**

#### **Theory**
The Facade pattern provides a unified, simplified interface to a set of interfaces in a subsystem.

**When to use:**
- Simplifying complex subsystems
- Providing a convenient API
- Reducing coupling between layers

#### **Implementation in C#**

```csharp
// Complex subsystem classes
public class PaymentProcessor
{
    public bool ValidatePaymentDetails(string cardNumber, string cvv)
    {
        // Complex validation logic
        return cardNumber.Length == 16 && cvv.Length == 3;
    }
}

public class FraudDetectionService
{
    public bool CheckForFraud(decimal amount, string customerId)
    {
        // Complex fraud detection logic
        return amount < 10000; // Simplified
    }
}

public class NotificationService
{
    public void SendPaymentConfirmation(string email, string orderId)
    {
        // Send email notification
        Console.WriteLine($"Payment confirmation sent to {email} for order {orderId}");
    }
}

public class InventoryService
{
    public bool ReserveItems(List<int> productIds)
    {
        // Reserve inventory
        return true; // Simplified
    }
}

// Facade
public interface ICheckoutFacade
{
    Task<CheckoutResult> ProcessCheckoutAsync(CheckoutRequest request);
}

public class CheckoutFacade : ICheckoutFacade
{
    private readonly PaymentProcessor _paymentProcessor;
    private readonly FraudDetectionService _fraudDetection;
    private readonly NotificationService _notification;
    private readonly InventoryService _inventory;
    private readonly IOrderRepository _orderRepository;

    public CheckoutFacade(
        PaymentProcessor paymentProcessor,
        FraudDetectionService fraudDetection,
        NotificationService notification,
        InventoryService inventory,
        IOrderRepository orderRepository)
    {
        _paymentProcessor = paymentProcessor;
        _fraudDetection = fraudDetection;
        _notification = notification;
        _inventory = inventory;
        _orderRepository = orderRepository;
    }

    public async Task<CheckoutResult> ProcessCheckoutAsync(CheckoutRequest request)
    {
        // Step 1: Validate payment details
        if (!_paymentProcessor.ValidatePaymentDetails(request.CardNumber, request.Cvv))
            return new CheckoutResult { Success = false, Message = "Invalid payment details" };

        // Step 2: Check for fraud
        if (!_fraudDetection.CheckForFraud(request.TotalAmount, request.CustomerId))
            return new CheckoutResult { Success = false, Message = "Transaction flagged as fraud" };

        // Step 3: Reserve inventory
        if (!_inventory.ReserveItems(request.ProductIds))
            return new CheckoutResult { Success = false, Message = "Items out of stock" };

        // Step 4: Create order
        var order = new Order
        {
            CustomerId = int.Parse(request.CustomerId),
            TotalAmount = request.TotalAmount,
            CreatedDate = DateTime.UtcNow,
            Status = OrderStatus.Confirmed
        };

        await _orderRepository.AddAsync(order);

        // Step 5: Send notification
        _notification.SendPaymentConfirmation(request.Email, order.Id.ToString());

        return new CheckoutResult
        {
            Success = true,
            Message = "Checkout completed successfully",
            OrderId = order.Id
        };
    }
}

// ASP.NET Core registration
// In Program.cs
builder.Services.AddScoped<PaymentProcessor>();
builder.Services.AddScoped<FraudDetectionService>();
builder.Services.AddScoped<NotificationService>();
builder.Services.AddScoped<InventoryService>();
builder.Services.AddScoped<ICheckoutFacade, CheckoutFacade>();

// Controller usage
[ApiController]
[Route("api/[controller]")]
public class CheckoutController : ControllerBase
{
    private readonly ICheckoutFacade _checkoutFacade;

    public CheckoutController(ICheckoutFacade checkoutFacade)
        => _checkoutFacade = checkoutFacade;

    [HttpPost]
    public async Task<IActionResult> Checkout([FromBody] CheckoutRequest request)
    {
        var result = await _checkoutFacade.ProcessCheckoutAsync(request);
        
        if (!result.Success)
            return BadRequest(result);

        return Ok(result);
    }
}

// Supporting classes
public class CheckoutRequest
{
    public string CustomerId { get; set; }
    public string Email { get; set; }
    public string CardNumber { get; set; }
    public string Cvv { get; set; }
    public decimal TotalAmount { get; set; }
    public List<int> ProductIds { get; set; }
}

public class CheckoutResult
{
    public bool Success { get; set; }
    public string Message { get; set; }
    public int OrderId { get; set; }
}
```

#### **Advantages & Disadvantages**

| Advantages | Disadvantages |
|-----------|---------------|
| Simplified interface for clients | Can become a "god object" |
| Decouples client from subsystems | Facade may need frequent updates |
| Easier to use and understand | May hide important details |
| Single point of coordination | Not always beneficial for all clients |

---

## **5. Behavioral Patterns** {#behavioral}

### **5.1 Strategy Pattern**

#### **Theory**
The Strategy pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable.

**When to use:**
- Different payment methods
- Different authentication mechanisms
- Different logging strategies
- Different notification channels

#### **Implementation in C#**

```csharp
// Strategy interface
public interface IDiscountStrategy
{
    decimal CalculateDiscount(decimal originalPrice, Customer customer);
}

// Concrete strategies
public class NoDiscountStrategy : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal originalPrice, Customer customer) => 0;
}

public class PercentageDiscountStrategy : IDiscountStrategy
{
    private readonly decimal _percentage;

    public PercentageDiscountStrategy(decimal percentage)
        => _percentage = percentage;

    public decimal CalculateDiscount(decimal originalPrice, Customer customer)
        => originalPrice * (_percentage / 100);
}

public class LoyaltyDiscountStrategy : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal originalPrice, Customer customer)
    {
        // Customers with 5+ purchases get 10% discount
        if (customer.TotalPurchases >= 5)
            return originalPrice * 0.10m;

        return 0;
    }
}

public class SeasonalDiscountStrategy : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal originalPrice, Customer customer)
    {
        // Black Friday: 30% discount
        if (DateTime.Now.Month == 11 && DateTime.Now.Day >= 24 && DateTime.Now.Day <= 30)
            return originalPrice * 0.30m;

        return 0;
    }
}

// Context
public class PricingEngine
{
    private IDiscountStrategy _discountStrategy;

    public void SetDiscountStrategy(IDiscountStrategy strategy)
        => _discountStrategy = strategy;

    public decimal CalculateFinalPrice(decimal originalPrice, Customer customer)
    {
        if (_discountStrategy == null)
            _discountStrategy = new NoDiscountStrategy();

        var discount = _discountStrategy.CalculateDiscount(originalPrice, customer);
        return originalPrice - discount;
    }
}

// ASP.NET Core implementation
public interface IDiscountStrategyFactory
{
    IDiscountStrategy GetStrategy(DiscountType type, params object[] args);
}

public class DiscountStrategyFactory : IDiscountStrategyFactory
{
    public IDiscountStrategy GetStrategy(DiscountType type, params object[] args)
    {
        return type switch
        {
            DiscountType.None => new NoDiscountStrategy(),
            DiscountType.Percentage => new PercentageDiscountStrategy((decimal)args[0]),
            DiscountType.Loyalty => new LoyaltyDiscountStrategy(),
            DiscountType.Seasonal => new SeasonalDiscountStrategy(),
            _ => throw new ArgumentException("Unknown discount type")
        };
    }
}

public enum DiscountType
{
    None,
    Percentage,
    Loyalty,
    Seasonal
}

// In Program.cs
builder.Services.AddScoped<IDiscountStrategyFactory, DiscountStrategyFactory>();
builder.Services.AddScoped<PricingEngine>();

// Controller usage
[ApiController]
[Route("api/[controller]")]
public class PricingController : ControllerBase
{
    private readonly PricingEngine _pricingEngine;
    private readonly IDiscountStrategyFactory _strategyFactory;

    public PricingController(
        PricingEngine pricingEngine,
        IDiscountStrategyFactory strategyFactory)
    {
        _pricingEngine = pricingEngine;
        _strategyFactory = strategyFactory;
    }

    [HttpPost("calculate-price")]
    public IActionResult CalculatePrice([FromBody] PricingRequest request)
    {
        var strategy = _strategyFactory.GetStrategy(request.DiscountType, request.DiscountValue);
        _pricingEngine.SetDiscountStrategy(strategy);

        var finalPrice = _pricingEngine.CalculateFinalPrice(request.OriginalPrice, request.Customer);

        return Ok(new { OriginalPrice = request.OriginalPrice, FinalPrice = finalPrice });
    }
}

public class PricingRequest
{
    public decimal OriginalPrice { get; set; }
    public DiscountType DiscountType { get; set; }
    public object DiscountValue { get; set; }
    public Customer Customer { get; set; }
}

public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int TotalPurchases { get; set; }
}
```

#### **Advantages & Disadvantages**

| Advantages | Disadvantages |
|-----------|---------------|
| Easy to switch algorithms at runtime | Clients must know all strategies |
| Eliminates conditional statements | Extra classes increase complexity |
| Open/Closed principle adherence | Performance overhead possible |
| Improves testability | |

---

### **5.2 Observer Pattern**

#### **Theory**
The Observer pattern defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified automatically.

**When to use:**
- Event notification systems
- Real-time updates
- MVC frameworks
- Event-driven architecture

#### **Implementation in C#**

```csharp
// Observer interface
public interface IOrderObserver
{
    Task OnOrderCreatedAsync(Order order);
    Task OnOrderStatusChangedAsync(Order order, OrderStatus previousStatus);
}

// Subject
public class OrderService
{
    private readonly List<IOrderObserver> _observers = new();

    public void Subscribe(IOrderObserver observer)
    {
        if (!_observers.Contains(observer))
            _observers.Add(observer);
    }

    public void Unsubscribe(IOrderObserver observer)
        => _observers.Remove(observer);

    private async Task NotifyOrderCreatedAsync(Order order)
    {
        foreach (var observer in _observers)
            await observer.OnOrderCreatedAsync(order);
    }

    private async Task NotifyOrderStatusChangedAsync(Order order, OrderStatus previousStatus)
    {
        foreach (var observer in _observers)
            await observer.OnOrderStatusChangedAsync(order, previousStatus);
    }

    public async Task<Order> CreateOrderAsync(OrderRequest request)
    {
        var order = new Order
        {
            CustomerId = request.CustomerId,
            TotalAmount = request.TotalAmount,
            CreatedDate = DateTime.UtcNow,
            Status = OrderStatus.Pending
        };

        // Notify all observers
        await NotifyOrderCreatedAsync(order);

        return order;
    }

    public async Task UpdateOrderStatusAsync(Order order, OrderStatus newStatus)
    {
        var previousStatus = order.Status;
        order.Status = newStatus;

        // Notify all observers
        await NotifyOrderStatusChangedAsync(order, previousStatus);
    }
}

// Concrete observers
public class EmailNotificationObserver : IOrderObserver
{
    private readonly IEmailService _emailService;

    public EmailNotificationObserver(IEmailService emailService)
        => _emailService = emailService;

    public async Task OnOrderCreatedAsync(Order order)
    {
        var emailContent = $"Your order #{order.Id} has been created. Total: ${order.TotalAmount}";
        await _emailService.SendEmailAsync("customer@example.com", "Order Created", emailContent);
    }

    public async Task OnOrderStatusChangedAsync(Order order, OrderStatus previousStatus)
    {
        var emailContent = $"Your order #{order.Id} status changed from {previousStatus} to {order.Status}";
        await _emailService.SendEmailAsync("customer@example.com", "Order Status Update", emailContent);
    }
}

public class InventoryObserver : IOrderObserver
{
    private readonly IInventoryService _inventoryService;

    public InventoryObserver(IInventoryService inventoryService)
        => _inventoryService = inventoryService;

    public async Task OnOrderCreatedAsync(Order order)
    {
        // Reduce inventory when order is created
        await _inventoryService.ReduceInventoryAsync(order.Id);
    }

    public async Task OnOrderStatusChangedAsync(Order order, OrderStatus previousStatus)
    {
        if (previousStatus == OrderStatus.Confirmed && order.Status == OrderStatus.Shipped)
        {
            // Update shipping information
            await _inventoryService.UpdateShippingAsync(order.Id);
        }
    }
}

public class AnalyticsObserver : IOrderObserver
{
    private readonly IAnalyticsService _analyticsService;

    public AnalyticsObserver(IAnalyticsService analyticsService)
        => _analyticsService = analyticsService;

    public async Task OnOrderCreatedAsync(Order order)
    {
        // Track order creation for analytics
        await _analyticsService.TrackEventAsync("order_created", new { OrderId = order.Id, Amount = order.TotalAmount });
    }

    public async Task OnOrderStatusChangedAsync(Order order, OrderStatus previousStatus)
    {
        // Track status changes
        await _analyticsService.TrackEventAsync("order_status_changed", new { OrderId = order.Id, NewStatus = order.Status });
    }
}

// ASP.NET Core registration
// In Program.cs
builder.Services.AddScoped<OrderService>();
builder.Services.AddScoped<IOrderObserver, EmailNotificationObserver>();
builder.Services.AddScoped<IOrderObserver, InventoryObserver>();
builder.Services.AddScoped<IOrderObserver, AnalyticsObserver>();

// Configure observers to subscribe
builder.Services.AddScoped(provider =>
{
    var orderService = provider.GetRequiredService<OrderService>();
    var emailObserver = provider.GetRequiredService<EmailNotificationObserver>();
    var inventoryObserver = provider.GetRequiredService<InventoryObserver>();
    var analyticsObserver = provider.GetRequiredService<AnalyticsObserver>();

    orderService.Subscribe(emailObserver);
    orderService.Subscribe(inventoryObserver);
    orderService.Subscribe(analyticsObserver);

    return orderService;
});

// Controller usage
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly OrderService _orderService;

    public OrdersController(OrderService orderService)
        => _orderService = orderService;

    [HttpPost]
    public async Task<IActionResult> CreateOrder([FromBody] OrderRequest request)
    {
        var order = await _orderService.CreateOrderAsync(request);
        return CreatedAtAction(nameof(GetOrder), new { id = order.Id }, order);
    }

    [HttpPut("{id}/status")]
    public async Task<IActionResult> UpdateOrderStatus(int id, [FromBody] OrderStatusUpdate update)
    {
        var order = new Order { Id = id }; // Fetch from DB in real scenario
        await _orderService.UpdateOrderStatusAsync(order, update.NewStatus);
        return Ok();
    }
}

public class OrderStatusUpdate
{
    public OrderStatus NewStatus { get; set; }
}
```

#### **Advantages & Disadvantages**

| Advantages | Disadvantages |
|-----------|---------------|
| Loose coupling between subjects and observers | Observers are notified in random order |
| Dynamic subscription/unsubscription | Memory leaks if not unsubscribed properly |
| Supports broadcast communication | Can cause memory usage issues |
| | Performance overhead for many observers |

---

### **5.3 Command Pattern**

#### **Theory**
The Command pattern encapsulates a request as an object, allowing you to parameterize clients with different requests, queue requests, and support undoable operations.

**When to use:**
- Undo/Redo functionality
- Task queuing
- Macro recording
- Transaction logging

#### **Implementation in C#**

```csharp
// Command interface
public interface ICommand
{
    Task ExecuteAsync();
    Task UndoAsync();
}

// Specific commands
public class CreateOrderCommand : ICommand
{
    private readonly OrderRequest _request;
    private readonly IOrderRepository _repository;
    private Order _createdOrder;

    public CreateOrderCommand(OrderRequest request, IOrderRepository repository)
    {
        _request = request;
        _repository = repository;
    }

    public async Task ExecuteAsync()
    {
        _createdOrder = new Order
        {
            CustomerId = _request.CustomerId,
            TotalAmount = _request.TotalAmount,
            CreatedDate = DateTime.UtcNow,
            Status = OrderStatus.Pending
        };

        await _repository.AddAsync(_createdOrder);
    }

    public async Task UndoAsync()
    {
        if (_createdOrder != null)
            await _repository.DeleteAsync(_createdOrder.Id);
    }
}

public class UpdateOrderCommand : ICommand
{
    private readonly int _orderId;
    private readonly OrderStatus _newStatus;
    private readonly IOrderRepository _repository;
    private OrderStatus _previousStatus;

    public UpdateOrderCommand(int orderId, OrderStatus newStatus, IOrderRepository repository)
    {
        _orderId = orderId;
        _newStatus = newStatus;
        _repository = repository;
    }

    public async Task ExecuteAsync()
    {
        var order = await _repository.GetByIdAsync(_orderId);
        _previousStatus = order.Status;
        order.Status = _newStatus;
        await _repository.UpdateAsync(order);
    }

    public async Task UndoAsync()
    {
        var order = await _repository.GetByIdAsync(_orderId);
        order.Status = _previousStatus;
        await _repository.UpdateAsync(order);
    }
}

// Command invoker
public class CommandInvoker
{
    private readonly Stack<ICommand> _history = new();
    private readonly Stack<ICommand> _redoStack = new();

    public async Task ExecuteAsync(ICommand command)
    {
        await command.ExecuteAsync();
        _history.Push(command);
        _redoStack.Clear(); // Clear redo stack when new command is executed
    }

    public async Task UndoAsync()
    {
        if (_history.Count == 0)
            throw new InvalidOperationException("No command to undo");

        var command = _history.Pop();
        await command.UndoAsync();
        _redoStack.Push(command);
    }

    public async Task RedoAsync()
    {
        if (_redoStack.Count == 0)
            throw new InvalidOperationException("No command to redo");

        var command = _redoStack.Pop();
        await command.ExecuteAsync();
        _history.Push(command);
    }

    public int GetHistoryCount() => _history.Count;
    public int GetRedoCount() => _redoStack.Count;
}

// ASP.NET Core registration
// In Program.cs
builder.Services.AddScoped<CommandInvoker>();

// Factory for creating commands
public interface ICommandFactory
{
    ICommand CreateOrderCommand(OrderRequest request);
    ICommand UpdateOrderCommand(int orderId, OrderStatus newStatus);
}

public class CommandFactory : ICommandFactory
{
    private readonly IOrderRepository _repository;

    public CommandFactory(IOrderRepository repository)
        => _repository = repository;

    public ICommand CreateOrderCommand(OrderRequest request)
        => new CreateOrderCommand(request, _repository);

    public ICommand UpdateOrderCommand(int orderId, OrderStatus newStatus)
        => new UpdateOrderCommand(orderId, newStatus, _repository);
}

builder.Services.AddScoped<ICommandFactory, CommandFactory>();

// Controller usage
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly CommandInvoker _invoker;
    private readonly ICommandFactory _commandFactory;

    public OrdersController(CommandInvoker invoker, ICommandFactory commandFactory)
    {
        _invoker = invoker;
        _commandFactory = commandFactory;
    }

    [HttpPost]
    public async Task<IActionResult> CreateOrder([FromBody] OrderRequest request)
    {
        var command = _commandFactory.CreateOrderCommand(request);
        await _invoker.ExecuteAsync(command);
        return Ok("Order created");
    }

    [HttpPut("{id}/status")]
    public async Task<IActionResult> UpdateOrderStatus(int id, [FromBody] OrderStatusUpdate update)
    {
        var command = _commandFactory.UpdateOrderCommand(id, update.NewStatus);
        await _invoker.ExecuteAsync(command);
        return Ok("Order status updated");
    }

    [HttpPost("undo")]
    public async Task<IActionResult> Undo()
    {
        try
        {
            await _invoker.UndoAsync();
            return Ok("Operation undone");
        }
        catch (InvalidOperationException ex)
        {
            return BadRequest(ex.Message);
        }
    }

    [HttpPost("redo")]
    public async Task<IActionResult> Redo()
    {
        try
        {
            await _invoker.RedoAsync();
            return Ok("Operation redone");
        }
        catch (InvalidOperationException ex)
        {
            return BadRequest(ex.Message);
        }
    }
}
```

#### **Advantages & Disadvantages**

| Advantages | Disadvantages |
|-----------|---------------|
| Decouples sender from receiver | Increased number of classes |
| Supports undo/redo functionality | Can be overkill for simple operations |
| Supports command queueing | Memory overhead for storing commands |
| Supports macro recording | Complexity increases with features |

---

## **6. ASP.NET Core Integration** {#aspnet-integration}

### **6.1 Unit of Work Pattern**

The Unit of Work pattern is commonly used in ASP.NET Core to manage multiple repositories within a single transaction.

```csharp
// Unit of Work interface
public interface IUnitOfWork : IDisposable
{
    IProductRepository Products { get; }
    IOrderRepository Orders { get; }
    ICustomerRepository Customers { get; }
    Task<int> SaveChangesAsync();
}

// Unit of Work implementation
public class UnitOfWork : IUnitOfWork
{
    private readonly AppDbContext _context;
    private IProductRepository _productRepository;
    private IOrderRepository _orderRepository;
    private ICustomerRepository _customerRepository;

    public UnitOfWork(AppDbContext context)
        => _context = context;

    public IProductRepository Products
    {
        get => _productRepository ??= new ProductRepository(_context);
    }

    public IOrderRepository Orders
    {
        get => _orderRepository ??= new OrderRepository(_context);
    }

    public ICustomerRepository Customers
    {
        get => _customerRepository ??= new CustomerRepository(_context);
    }

    public async Task<int> SaveChangesAsync()
        => await _context.SaveChangesAsync();

    public void Dispose()
        => _context?.Dispose();
}

// ASP.NET Core registration
// In Program.cs
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();

// Controller usage
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IUnitOfWork _unitOfWork;

    public OrdersController(IUnitOfWork unitOfWork)
        => _unitOfWork = unitOfWork;

    [HttpPost]
    public async Task<IActionResult> CreateOrderWithCustomer([FromBody] CompleteOrderRequest request)
    {
        // Create or update customer
        var customer = await _unitOfWork.Customers.GetByIdAsync(request.CustomerId);
        if (customer == null)
        {
            customer = new Customer { Id = request.CustomerId, Name = request.CustomerName };
            await _unitOfWork.Customers.AddAsync(customer);
        }

        // Create order
        var order = new Order
        {
            CustomerId = customer.Id,
            TotalAmount = request.TotalAmount,
            Status = OrderStatus.Pending
        };
        await _unitOfWork.Orders.AddAsync(order);

        // Save all changes in one transaction
        await _unitOfWork.SaveChangesAsync();

        return Ok(order);
    }
}
```

---

### **6.2 CQRS Pattern with MediatR**

CQRS (Command Query Responsibility Segregation) separates read and write operations.

```csharp
// Install MediatR: dotnet add package MediatR

// Query
public class GetProductQuery : IRequest<ProductDto>
{
    public int Id { get; set; }
}

// Query handler
public class GetProductHandler : IRequestHandler<GetProductQuery, ProductDto>
{
    private readonly IProductRepository _repository;

    public GetProductHandler(IProductRepository repository)
        => _repository = repository;

    public async Task<ProductDto> Handle(GetProductQuery request, CancellationToken ct)
    {
        var product = await _repository.GetByIdAsync(request.Id);
        return product == null ? null : new ProductDto
        {
            Id = product.Id,
            Name = product.Name,
            Price = product.Price
        };
    }
}

// Command
public class CreateProductCommand : IRequest<int>
{
    public string Name { get; set; }
    public decimal Price { get; set; }
}

// Command handler
public class CreateProductHandler : IRequestHandler<CreateProductCommand, int>
{
    private readonly IProductRepository _repository;

    public CreateProductHandler(IProductRepository repository)
        => _repository = repository;

    public async Task<int> Handle(CreateProductCommand request, CancellationToken ct)
    {
        var product = new Product
        {
            Name = request.Name,
            Price = request.Price
        };
        await _repository.AddAsync(product);
        return product.Id;
    }
}

// ASP.NET Core registration
// In Program.cs
builder.Services.AddMediatR(typeof(Program));

// Controller usage
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IMediator _mediator;

    public ProductsController(IMediator mediator)
        => _mediator = mediator;

    [HttpGet("{id}")]
    public async Task<IActionResult> GetProduct(int id)
    {
        var product = await _mediator.Send(new GetProductQuery { Id = id });
        return Ok(product);
    }

    [HttpPost]
    public async Task<IActionResult> CreateProduct([FromBody] CreateProductCommand command)
    {
        var productId = await _mediator.Send(command);
        return CreatedAtAction(nameof(GetProduct), new { id = productId }, null);
    }
}
```

---

## **7. Real-World Implementation** {#real-world}

### **Complete E-Commerce API Example**

```csharp
// Models
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
}

public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public DateTime CreatedDate { get; set; }
    public decimal TotalAmount { get; set; }
    public OrderStatus Status { get; set; }
}

public enum OrderStatus
{
    Pending,
    Confirmed,
    Shipped,
    Delivered,
    Cancelled
}

// Repositories
public interface IProductRepository : IRepository<Product>
{
    Task<IEnumerable<Product>> GetByPriceRangeAsync(decimal min, decimal max);
}

public class ProductRepository : GenericRepository<Product>, IProductRepository
{
    public ProductRepository(AppDbContext context) : base(context) { }

    public async Task<IEnumerable<Product>> GetByPriceRangeAsync(decimal min, decimal max)
        => await _dbSet.Where(p => p.Price >= min && p.Price <= max).ToListAsync();
}

// Services
public interface IOrderService
{
    Task<Order> CreateOrderAsync(CreateOrderRequest request);
    Task UpdateOrderStatusAsync(int orderId, OrderStatus status);
}

public class OrderService : IOrderService
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly IOrderObserver[] _observers;

    public OrderService(IUnitOfWork unitOfWork, IOrderObserver[] observers)
    {
        _unitOfWork = unitOfWork;
        _observers = observers;
    }

    public async Task<Order> CreateOrderAsync(CreateOrderRequest request)
    {
        var order = new Order
        {
            CustomerId = request.CustomerId,
            TotalAmount = request.TotalAmount,
            CreatedDate = DateTime.UtcNow,
            Status = OrderStatus.Pending
        };

        await _unitOfWork.Orders.AddAsync(order);
        await _unitOfWork.SaveChangesAsync();

        // Notify observers
        foreach (var observer in _observers)
            await observer.OnOrderCreatedAsync(order);

        return order;
    }

    public async Task UpdateOrderStatusAsync(int orderId, OrderStatus status)
    {
        var order = await _unitOfWork.Orders.GetByIdAsync(orderId);
        var previousStatus = order.Status;
        
        order.Status = status;
        await _unitOfWork.Orders.UpdateAsync(order);
        await _unitOfWork.SaveChangesAsync();

        // Notify observers
        foreach (var observer in _observers)
            await observer.OnOrderStatusChangedAsync(order, previousStatus);
    }
}

// Dependency Injection in Program.cs
var builder = WebApplicationBuilder.CreateBuilder(args);

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

// Repository pattern
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();

// Services
builder.Services.AddScoped<IOrderService, OrderService>();

// Observers
builder.Services.AddScoped<IOrderObserver, EmailNotificationObserver>();
builder.Services.AddScoped<IOrderObserver, InventoryObserver>();

builder.Services.AddControllers();

var app = builder.Build();
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();

// Controllers
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;

    public OrdersController(IOrderService orderService)
        => _orderService = orderService;

    [HttpPost]
    public async Task<IActionResult> CreateOrder([FromBody] CreateOrderRequest request)
    {
        var order = await _orderService.CreateOrderAsync(request);
        return CreatedAtAction(nameof(GetOrder), new { id = order.Id }, order);
    }

    [HttpPut("{id}/status")]
    public async Task<IActionResult> UpdateOrderStatus(int id, [FromBody] OrderStatusUpdate update)
    {
        await _orderService.UpdateOrderStatusAsync(id, update.NewStatus);
        return Ok();
    }
}
```

---

## **8. Best Practices** {#best-practices}

| Practice | Description |
|----------|-------------|
| **Single Responsibility** | Each class should have one reason to change |
| **Open/Closed Principle** | Open for extension, closed for modification |
| **Liskov Substitution** | Derived classes should be substitutable for base classes |
| **Interface Segregation** | Clients should not depend on interfaces they don't use |
| **Dependency Inversion** | Depend on abstractions, not concrete implementations |
| **DRY** | Don't Repeat Yourself - avoid code duplication |
| **KISS** | Keep It Simple, Stupid - don't over-engineer |
| **YAGNI** | You Aren't Gonna Need It - avoid premature complexity |

---

## **Conclusion**

Design patterns are essential tools for building scalable, maintainable ASP.NET Core applications. Choose patterns based on your specific needs rather than applying all of them indiscriminately. Mastering these patterns will significantly improve your code quality and team productivity.

**Key Takeaways:**
- ✅ Use patterns to solve recurring problems
- ✅ Combine multiple patterns for complex scenarios
- ✅ Always consider readability and maintainability
- ✅ Follow SOLID principles alongside patterns
- ✅ Test thoroughly when using patterns
- ✅ Document your pattern usage

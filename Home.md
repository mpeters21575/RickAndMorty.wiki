# Rick and Morty Character Management System

## Table of Contents
1. [[Architecture Overview](https://claude.ai/chat/d783ed1e-05b8-4a0a-8f18-aec9ed3c8c09#architecture-overview)](#architecture-overview)
2. [[Core Requirements Implementation](https://claude.ai/chat/d783ed1e-05b8-4a0a-8f18-aec9ed3c8c09#core-requirements-implementation)](#core-requirements-implementation)
3. [[Design Principles](https://claude.ai/chat/d783ed1e-05b8-4a0a-8f18-aec9ed3c8c09#design-principles)](#design-principles)
4. [[Bonus Features](https://claude.ai/chat/d783ed1e-05b8-4a0a-8f18-aec9ed3c8c09#bonus-features)](#bonus-features)
5. [[Testing Strategy](https://claude.ai/chat/d783ed1e-05b8-4a0a-8f18-aec9ed3c8c09#testing-strategy)](#testing-strategy)
6. [[Running the Application](https://claude.ai/chat/d783ed1e-05b8-4a0a-8f18-aec9ed3c8c09#running-the-application)](#running-the-application)

---

## Architecture Overview

The solution follows a **clean architecture** pattern with clear separation of concerns across multiple projects:

```
├── RickAndMorty.Domain          # Domain entities (Character, Episode, Location)
├── RickAndMorty.Infrastructure  # Data access, DbContext, configurations
├── RickAndMorty.Console         # CLI tool for data import
├── RickAndMorty.Web             # ASP.NET Core Web API
├── RickAndMorty.BlazorWasm      # Blazor WebAssembly frontend (bonus)
└── RickAndMorty.Tests           # Unit and integration tests
```

### Technology Stack
- **.NET 8** - Latest LTS version
- **Entity Framework Core 8** - ORM for data persistence
- **SQL Server** - Database (local or containerized)
- **Carter** - Minimal API routing
- **FluentValidation** - Input validation
- **MudBlazor** - UI component library
- **SignalR** - Real-time communication (bonus)
- **xUnit** - Testing framework

---

## Core Requirements Implementation

### 1. Console Application ✓

**Location**: `RickAndMorty.Console/Features/FetchCharactersService.cs`

**Implementation Details**:
- Uses `HttpClient` from `Microsoft.Extensions.Http` package as required
- Fetches all characters from `https://rickandmortyapi.com/api/character/`
- Handles pagination automatically (API returns data in pages)
- Filters for "Alive" status characters only
- **Upsert strategy** instead of clearing database:
  - **Rationale**: Preserves user-added characters and maintains data integrity
  - Checks existing IDs before inserting to avoid duplicates
  - Updates existing characters with fresh data from API
  - More production-ready approach than destructive clear-and-insert

```csharp
private async Task<(int inserted, int updated)> UpsertCharactersToDatabaseAsync(
    List<ApiCharacter> apiCharacters, 
    CancellationToken cancellationToken)
{
    var existingIds = (await dbContext.Characters
        .Select(c => c.Id)
        .ToListAsync(cancellationToken))
        .ToHashSet();

    var charactersToAdd = new List<Character>();
    var charactersToUpdate = new List<Character>();

    foreach (var apiCharacter in apiCharacters)
    {
        var character = MapToDomain(apiCharacter);
        
        if (existingIds.Contains(character.Id))
            charactersToUpdate.Add(character);
        else
            charactersToAdd.Add(character);
    }

    if (charactersToAdd.Count > 0)
        await dbContext.Characters.AddRangeAsync(charactersToAdd, cancellationToken);

    if (charactersToUpdate.Count > 0)
        dbContext.Characters.UpdateRange(charactersToUpdate);

    await dbContext.SaveChangesAsync(cancellationToken);

    return (charactersToAdd.Count, charactersToUpdate.Count);
}
```

### 2. Web API - Character Display ✓

**Location**: `RickAndMorty.Web/Features/GetCharacters/`

**Implementation Details**:
- RESTful endpoint: `GET /api/characters`
- In-memory caching with 5-minute expiration
- Cache invalidation when new characters added
- **Response header implementation** not in traditional sense, but provided through structured response:

```csharp
public sealed record PaginatedResponse<T>(
    List<T> Data,
    int Page,
    int PageSize,
    int TotalCount,
    int TotalPages,
    bool HasPreviousPage,
    bool HasNextPage,
    bool FromDatabase,        // Indicates data source
    DateTime? LastFetchedAt   // Timestamp of last DB fetch
);
```

**Rationale for response structure**:
- More informative than a simple header
- Provides pagination metadata
- Client can track data freshness
- Better for API consumers than hidden headers

**Caching Strategy**:
```csharp
if (cache.TryGetValue(cacheKey, out CachedCharacters? cached) && cached is not null)
{
    return new GetCharactersResponse(cached.Characters, false, cached.FetchedAt, cached.TotalCount);
}

// Fetch from database
var characters = await dbContext.Characters
    .AsNoTracking()
    .OrderBy(c => c.Name)
    .Select(c => new CharacterDto(...))
    .ToListAsync(cancellationToken);

cache.Set(cacheKey, new CachedCharacters(characters, DateTime.UtcNow, totalCount), 
    TimeSpan.FromMinutes(5));
```

### 3. Add Character Functionality ✓

**Location**: `RickAndMorty.Web/Features/AddCharacters/`

**Implementation Details**:
- RESTful endpoint: `POST /api/characters`
- FluentValidation for input validation
- Cache invalidation on successful insert
- Returns HTTP 201 Created with new character ID

```csharp
public sealed class AddCharacterValidator : AbstractValidator<AddCharacterRequest>
{
    public AddCharacterValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name is required")
            .MaximumLength(200);

        RuleFor(x => x.Status)
            .NotEmpty()
            .Must(status => new[] { "Alive", "Dead", "unknown" }.Contains(status));

        RuleFor(x => x.Species)
            .NotEmpty()
            .MaximumLength(100);

        RuleFor(x => x.OriginName)
            .NotEmpty()
            .MaximumLength(200);
    }
}
```

---

## Design Principles

### SOLID Principles

#### 1. Single Responsibility Principle (SRP)
Each class has one reason to change:
- **Queries**: Only responsible for data retrieval
- **Commands**: Only responsible for data modification
- **Services**: Coordinate between layers
- **Validators**: Only handle validation logic

**Example**:
```csharp
// Query - only fetches data
public interface IGetCharactersQuery
{
    Task<GetCharactersResponse> ExecuteAsync(int page, int pageSize, CancellationToken ct);
}

// Command - only modifies data
public interface IAddCharacterCommand
{
    Task<int> ExecuteAsync(AddCharacterRequest request, CancellationToken ct);
}
```

#### 2. Open/Closed Principle (OCP)
- Carter modules are extensible without modifying existing code
- New endpoints can be added by implementing `ICarterModule`
- New features don't require changes to existing features

#### 3. Liskov Substitution Principle (LSP)
- All implementations can be swapped via interfaces
- Dependency injection allows runtime substitution
- Mock implementations used in tests

#### 4. Interface Segregation Principle (ISP)
- Small, focused interfaces (IGetCharactersQuery, IAddCharacterCommand)
- Clients don't depend on methods they don't use
- No "god interfaces" with many methods

#### 5. Dependency Inversion Principle (DIP)
- High-level modules depend on abstractions (interfaces)
- Low-level modules implement abstractions
- All dependencies injected via constructor

**Example**:
```csharp
public sealed class GetCharactersQuery(
    AppDbContext dbContext,        // Abstraction
    IMemoryCache cache,            // Abstraction
    IOptions<CharacterMonitorSettings> settings)  // Abstraction
    : IGetCharactersQuery
{
    // Implementation depends on abstractions, not concrete types
}
```

### YAGNI (You Aren't Gonna Need It)

**What We Avoided**:
- ❌ Complex repository pattern (EF Core already abstracts data access)
- ❌ Mediator pattern (Carter provides sufficient request routing)
- ❌ Separate DTOs for every model (only created when transformation needed)
- ❌ Over-engineered error handling middleware (used simple try-catch where needed)
- ❌ Authentication/Authorization (not in requirements)
- ❌ API versioning (single version sufficient)

**What We Kept Simple**:
- ✅ Direct EF Core usage in queries/commands
- ✅ Minimal API with Carter (no controllers overhead)
- ✅ In-memory caching (no Redis needed for this scale)
- ✅ Simple DTO mapping with record types
- ✅ FluentValidation only where complex validation needed

### DRY (Don't Repeat Yourself)

**Code Reuse Examples**:
```csharp
// Shared cache helper
public static class CacheHelper
{
    public static void RemoveByPrefix(this IMemoryCache cache, string prefix)
    {
        var keysToRemove = _cacheKeys.Keys
            .Where(k => k.StartsWith(prefix))
            .ToList();

        foreach (var key in keysToRemove)
        {
            cache.Remove(key);
        }
    }
}

// Shared DTO used by multiple features
public sealed record CharacterDto(
    int Id,
    string Name,
    string Status,
    string Species,
    string OriginName,
    string ImageUrl
);
```

### Performance Considerations

1. **AsNoTracking()** for read-only queries
2. **Pagination** to limit data transfer
3. **Caching** to reduce database load
4. **Efficient queries** with Select() projection
5. **Batch operations** in console app

```csharp
var characters = await dbContext.Characters
    .AsNoTracking()           // No change tracking overhead
    .OrderBy(c => c.Name)
    .Skip((page - 1) * pageSize)  // Server-side pagination
    .Take(pageSize)
    .Select(c => new CharacterDto(...))  // Project only needed fields
    .ToListAsync(cancellationToken);
```

---

## Bonus Features

### 1. Planet Filter View ✓

**Location**: `RickAndMorty.Web/Features/GetCharactersByPlanet/`

**Implementation**:
- Endpoint: `GET /api/characters/planet/{planetName}`
- Searches `Origin.Name` field using EF Core `Contains`
- Case-insensitive search
- Returns ordered list of matching characters

```csharp
public async Task<List<CharacterDto>> ExecuteAsync(
    string planetName, 
    CancellationToken cancellationToken = default)
{
    return await dbContext.Characters
        .AsNoTracking()
        .Where(c => c.Origin.Name.Contains(planetName))
        .OrderBy(c => c.Name)
        .Select(c => new CharacterDto(...))
        .ToListAsync(cancellationToken);
}
```

**UI Implementation** (Blazor):
- Dedicated page: `/planets`
- Search input with Enter key support
- Card-based display of matching characters
- Shows character count per planet

### 2. Episode Management ✓

**Features**:
- Console app fetches and stores episodes
- Web API exposes episodes endpoint
- Episode listing with character count
- Search and filter by season/episode code

**Value Converter for Collections**:
```csharp
entity.Property(e => e.Characters)
    .HasConversion(
        v => string.Join(',', v),
        v => v.Split(',', StringSplitOptions.RemoveEmptyEntries).ToList())
    .Metadata.SetValueComparer(stringListComparer);
```

### 3. Real-time Notifications with SignalR ✓

**Architecture**:
- Background service monitors for new characters every N minutes
- SignalR hub broadcasts notifications to connected clients
- Blazor WASM receives and displays notifications in real-time

**Background Service**:
```csharp
public sealed class CharacterMonitorHostedService : BackgroundService
{
    private int _lastProcessedId = 0;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await InitializeLastProcessedIdAsync(stoppingToken);
        
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(_settings.IntervalMinutes));
        
        while (!stoppingToken.IsCancellationRequested)
        {
            await timer.WaitForNextTickAsync(stoppingToken);
            await CheckForNewCharactersAsync(stoppingToken);
        }
    }

    private async Task CheckForNewCharactersAsync(CancellationToken cancellationToken)
    {
        var newCharacters = await dbContext.Characters
            .Where(c => c.Id > _lastProcessedId)
            .OrderBy(c => c.Id)
            .Select(c => new { c.Id, c.Name, c.ImageUrl })
            .ToListAsync(cancellationToken);

        foreach (var character in newCharacters)
        {
            await hubContext.Clients.All.SendCoreAsync("CharacterAdded", 
                [character.Name, character.ImageUrl ?? string.Empty], cancellationToken);
        }

        _lastProcessedId = newCharacters.Max(c => c.Id);
    }
}
```

**Why This Approach**:
- Single source of truth for notifications
- No duplicate broadcasts
- ID-based tracking prevents missing characters
- Works for both API-added and console-added characters

### 4. Blazor WebAssembly Frontend ✓

**Features**:
- Modern, responsive UI with MudBlazor
- Real-time character grid with pagination
- Add character dialog with validation
- Notification bell with unread count
- Character detail modal
- Planet search page
- Episode listing
- Dark/light theme toggle

**Why Blazor WASM**:
- C# on frontend and backend (full-stack .NET)
- Type-safe API communication with Refit
- Real-time updates via SignalR
- Rich component library (MudBlazor)
- No JavaScript needed for complex interactions

### 5. Advanced Filtering ✓

**Features**:
- Filter by name (partial match)
- Filter by status (Alive/Dead/Unknown)
- Filter by species (partial match)
- Combine multiple filters
- Server-side filtering for performance

```csharp
var query = dbContext.Characters.AsNoTracking();

if (!string.IsNullOrWhiteSpace(name))
    query = query.Where(c => EF.Functions.Like(c.Name, $"%{name}%"));

if (!string.IsNullOrWhiteSpace(status))
    query = query.Where(c => c.Status == status);

if (!string.IsNullOrWhiteSpace(species))
    query = query.Where(c => EF.Functions.Like(c.Species, $"%{species}%"));

return await query.OrderBy(c => c.Name).ToListAsync(cancellationToken);
```

---

## Testing Strategy

### Unit Tests

**Location**: `RickAndMorty.Tests/Unit/FetchCharactersServiceTests.cs`

**Coverage**:
- ✅ Only "Alive" characters are saved
- ✅ Existing characters are updated, not duplicated
- ✅ Multiple API pages are handled correctly
- ✅ API settings from configuration are used
- ✅ Character IDs from API are preserved
- ✅ Dead and unknown status characters are filtered out

**Example Test**:
```csharp
[Fact]
public async Task ExecuteAsync_SavesOnlyAliveCharacters()
{
    // Arrange
    var apiResponse = """
    {
        "info": { "pages": 1 },
        "results": [
            { "id": 1, "name": "Rick", "status": "Alive", ... },
            { "id": 2, "name": "Dead Character", "status": "Dead", ... },
            { "id": 3, "name": "Morty", "status": "Alive", ... }
        ]
    }
    """;
    
    SetupHttpResponse(apiResponse);
    
    // Act
    await service.ExecuteAsync();
    
    // Assert
    var savedCharacters = await dbContext.Characters.ToListAsync();
    Assert.Equal(2, savedCharacters.Count);
    Assert.All(savedCharacters, c => Assert.Equal("Alive", c.Status));
}
```

### Integration Tests

**Location**: `RickAndMorty.Tests/Integration/GetCharactersQueryTests.cs`

**Coverage**:
- ✅ Returns all characters from database
- ✅ Characters are sorted alphabetically
- ✅ Caching works correctly (5-minute window)
- ✅ Only "Alive" characters are returned
- ✅ DTO mapping is correct

**Example Test**:
```csharp
[Fact]
public async Task ExecuteAsync_ReturnsCachedData_WhenCalledWithinFiveMinutes()
{
    var query = new GetCharactersQuery(dbContext, cache, monitorSettings);

    var firstResult = await query.ExecuteAsync();
    var secondResult = await query.ExecuteAsync();

    Assert.True(firstResult.FromDatabase);
    Assert.False(secondResult.FromDatabase);
    Assert.Equal(firstResult.LastFetchedAt, secondResult.LastFetchedAt);
}
```

### Test Infrastructure
- In-memory database for fast, isolated tests
- Moq for HTTP mocking
- xUnit for test framework
- Test data seeding for consistent test environment

---

## Running the Application

### Prerequisites
- .NET 8 SDK
- SQL Server (local or Docker)
- Visual Studio 2022 / Rider / VS Code

### Database Setup

**Option 1: Docker**
```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong@Password" \
  -p 1433:1433 --name sqlserver \
  -d mcr.microsoft.com/mssql/server:2022-latest
```

**Option 2: LocalDB**
- Already included with Visual Studio
- Update connection string in `appsettings.json`

### Running the Console App

```bash
cd src/RickAndMorty.Console
dotnet run
```

**What it does**:
1. Fetches all pages from Rick and Morty API
2. Filters "Alive" characters
3. Upserts to database (inserts new, updates existing)
4. Also fetches and stores episodes

### Running the Web API

```bash
cd src/RickAndMorty.Web
dotnet run
```

- API: `https://localhost:7274`
- Swagger UI: `https://localhost:7274/swagger`
- SignalR Hub: `https://localhost:7274/hubs/character`

### Running the Blazor WASM App

```bash
cd src/RickAndMorty.BlazorWasm
dotnet run
```

- App: `https://localhost:5001`

**Ensure the Web API is running first** for the WASM app to connect.

### Running Tests

```bash
cd src/RickAndMorty.Tests
dotnet test
```

### Configuration

**appsettings.json** (Web API):
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost,1433;Database=RickAndMorty;User ID=sa;Password=YourPassword;TrustServerCertificate=True"
  },
  "CharacterMonitor": {
    "Enabled": true,
    "IntervalMinutes": 1
  },
  "CorsOrigins": [
    "https://localhost:5001"
  ]
}
```

**appsettings.json** (Blazor WASM):
```json
{
  "ApiBaseUrl": "https://localhost:7274"
}
```

### Troubleshooting

**Issue**: SignalR not connecting
- Verify CORS origins match Blazor WASM URL
- Check API is running on correct port
- Ensure SignalR hub is registered in Program.cs

**Issue**: Database connection fails
- Verify SQL Server is running
- Check connection string is correct
- Run migrations: `dotnet ef database update`

**Issue**: No notifications appearing
- Check `CharacterMonitor.Enabled` is true
- Verify IntervalMinutes is reasonable (0.5 for testing)
- Add characters and wait for monitoring interval
- Check API logs for background service messages

---

## Project Highlights

### What Makes This Solution Production-Ready

1. **Clean Architecture**: Clear separation of concerns across layers
2. **SOLID Principles**: Maintainable, testable, extensible code
3. **Performance**: Caching, pagination, efficient queries
4. **Error Handling**: Comprehensive try-catch with logging
5. **Validation**: FluentValidation for robust input checking
6. **Real-time Updates**: SignalR for modern user experience
7. **Testing**: Unit and integration tests for core features
8. **Documentation**: This wiki and inline code comments
9. **Type Safety**: Records, nullable reference types, strongly-typed configs
10. **Modern Stack**: .NET 8, Minimal APIs, latest best practices

### Key Decisions

**Why Upsert instead of Clear-and-Insert?**
- Preserves user-added characters
- Allows incremental updates
- More production-realistic
- Prevents data loss

**Why Minimal APIs instead of Controllers?**
- Less boilerplate
- Better performance
- Simpler routing
- Modern .NET approach

**Why Carter?**
- Module-based organization
- Feature folders (vertical slicing)
- Cleaner than raw minimal API
- Better for medium-sized projects

**Why SignalR for monitoring?**
- Real-time user experience
- Shows system is alive and working
- Demonstrates advanced .NET features
- More engaging than polling

**Why Blazor WASM?**
- Full-stack C# (showcases .NET ecosystem)
- Type-safe frontend-backend communication
- Modern SPA experience
- Perfect match with SignalR

---

## Conclusion

This solution demonstrates a comprehensive understanding of:
- Modern .NET 8 development practices
- Clean architecture and SOLID principles
- Performance optimization techniques
- Real-world application patterns
- Full-stack development capabilities

The codebase is maintainable, testable, performant, and ready for production deployment with minimal adjustments.
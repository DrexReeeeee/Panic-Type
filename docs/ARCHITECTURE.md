# Architecture Documentation

## System Overview

**Panic-Type Horror Terminal** is a web-based psychological horror typing game built using modern .NET technologies. The application follows a client-server architecture with Blazor WebAssembly providing the interactive frontend and ASP.NET Core serving as the backend API.

## High-Level Architecture

```
┌─────────────────┐    HTTPS/WebSocket    ┌─────────────────┐
│   Web Browser   │◄────────────────────►│ ASP.NET Core    │
│                 │                      │ Server          │
│ ┌─────────────┐ │                      │                 │
│ │ Blazor WASM │ │                      │ ┌─────────────┐ │
│ │ Client      │ │◄────────────────────►│ │ API         │ │
│ └─────────────┘ │                      │ │ Controllers │ │
└─────────────────┘                      │ └─────────────┘ │
                                         └─────────────────┘
                                                 │
                                                 ▼
                                      ┌─────────────────┐
                                      │   Future:       │
                                      │   Database      │
                                      │   (SQL Server/  │
                                      │    PostgreSQL)  │
                                      └─────────────────┘
```

## Technology Stack

### Frontend (Blazor WebAssembly)

- **Framework**: .NET 7.0 Blazor WebAssembly
- **Language**: C# 11
- **UI Framework**: Razor Components with HTML/CSS/JavaScript
- **State Management**: Component-based state with localStorage persistence
- **Styling**: Custom CSS with animations and responsive design
- **Audio**: HTML5 Audio API with JavaScript interop
- **Video**: HTML5 Video for VHS interludes

### Backend (ASP.NET Core)

- **Framework**: .NET 7.0 ASP.NET Core
- **Language**: C# 11
- **Web Framework**: Minimal API pattern
- **Hosting**: Kestrel web server
- **Configuration**: JSON-based appsettings
- **CORS**: Configured for Blazor client

### Shared Components

- **Framework**: .NET Standard 2.1
- **Models**: GameState enum and shared data structures
- **Cross-platform**: Compatible with both WASM and server

## Component Architecture

### Client-Side Components

#### App.razor (Root Component)

```razor
<Router AppAssembly="@typeof(App).Assembly">
    <Found Context="routeData">
        <RouteView RouteData="@routeData" DefaultLayout="@typeof(MainLayout)" />
    </Found>
    <NotFound>
        <PageTitle>Not found</PageTitle>
        <LayoutView Layout="@typeof(MainLayout)">
            <p role="alert">Sorry, there's nothing at this address.</p>
        </LayoutView>
    </NotFound>
</Router>
```

**Responsibilities**:
- Application routing
- Global layout application
- 404 error handling

#### MainLayout.razor (Layout Component)

```razor
@inherits LayoutComponentBase

<div class="page">
    <div class="sidebar">
        <NavMenu />
    </div>

    <main>
        <div class="top-row px-4">
            <a href="https://docs.microsoft.com/aspnet/" target="_blank">About</a>
        </div>

        <article class="content px-4">
            @Body
        </article>
    </main>
</div>
```

**Responsibilities**:
- Page structure and navigation
- Consistent layout across pages
- Sidebar navigation

#### Index.razor (Start Page)

**State Management**:
```csharp
private bool showPlayerSetup = false;
private string playerName = "";
private bool hasAutoReloaded = false;
```

**Key Features**:
- Player onboarding flow
- Game mode selection
- Story and instructions display
- Credits section

#### Typing.razor (Game Page)

**Core State**:
```csharp
private GameState CurrentState = GameState.ThreatIncoming;
private string CurrentCommand = "";
private string UserInput = "";
private int TimerSeconds = 0;
private int currentDay = 1;
private int systemIntegrity = 100;
private int totalPoints = 0;
```

**Complex Logic**:
- Real-time typing validation
- Timer management with multiple System.Threading.Timer instances
- Entity approach mechanics
- Meme challenge system
- Day progression and VHS playback

### Server-Side Architecture

#### Program.cs (Server Entry Point)

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddControllersWithViews();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (!app.Environment.IsDevelopment())
{
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller}/{action=Index}/{id?}");

app.MapFallbackToFile("index.html");

app.Run();
```

**Middleware Pipeline**:
1. **HTTPS Redirection**: Forces secure connections
2. **Static Files**: Serves client assets from wwwroot
3. **Routing**: Maps URLs to controllers
4. **Fallback**: Serves index.html for SPA routing

#### Controllers

**WeatherForecastController.cs** (Example):
```csharp
[ApiController]
[Route("[controller]")]
public class WeatherForecastController : ControllerBase
{
    [HttpGet]
    public IEnumerable<WeatherForecast> Get()
    {
        // Implementation
    }
}
```

**Future Controllers**:
- **GameController**: Multiplayer game management
- **LeaderboardController**: Score tracking and retrieval
- **PlayerController**: User profile management

## Data Flow

### Single-Player Flow

1. **Initialization**:
   - Load player name from localStorage
   - Initialize game settings and day configuration
   - Start ambient audio

2. **Game Loop**:
   ```
   ThreatIncoming (5s) → TypingActive → [Success/Failure]
   Success: Resolved → Next Round
   Failure: Jumpscare → Game Over
   ```

3. **Day Progression**:
   - Complete 25 rounds → VHS Playback → Day Complete → Next Day
   - Day 5 completion → Survived screen

4. **Persistence**:
   - Save progress after each day
   - Store final score on completion

### Multi-Player Flow (Future)

```
Client → SignalR Hub → Game Room
                    ↓
              Room State Broadcast
                    ↓
Client ← Real-time Updates ← Other Players
```

## State Management

### Component State

Each Razor component manages its own state using private fields:

```csharp
// Game state
private GameState CurrentState = GameState.ThreatIncoming;

// UI state
private bool showPlayerSetup = false;
private string playerName = "";

// Game mechanics
private int currentDay = 1;
private int systemIntegrity = 100;
private int totalPoints = 0;
```

**State Updates**:
- Triggered by user input, timers, or API responses
- UI re-renders automatically via Blazor's change detection
- Manual `StateHasChanged()` calls when needed

### Persistence Layer

**localStorage Integration**:
```csharp
// Save progress
await JS.InvokeVoidAsync("localStorage.setItem", "gameProgress",
    System.Text.Json.JsonSerializer.Serialize(progress));

// Load progress
var stored = await JS.InvokeAsync<string>("localStorage.getItem", "gameProgress");
if (!string.IsNullOrEmpty(stored))
{
    var progress = System.Text.Json.JsonSerializer.Deserialize<GameProgress>(stored);
}
```

**Data Structures**:
```csharp
public class GameProgress
{
    public string Player { get; set; }
    public int CurrentDay { get; set; }
    public int CurrentRound { get; set; }
    public int TotalScore { get; set; }
    public int Integrity { get; set; }
    public DateTime Timestamp { get; set; }
}
```

## Audio System Architecture

### HTML5 Audio Integration

**Audio Elements** (in index.html):
```html
<!-- Ambient background -->
<audio id="ambient-sound" loop>
    <source src="/sounds/ambient.mp3" type="audio/mpeg">
</audio>

<!-- Sound effects -->
<audio id="static-sound">
    <source src="/sounds/static.mp3" type="audio/mpeg">
</audio>
```

**JavaScript Functions**:
```javascript
function playJumpscare() {
    // Stop ambient, play jumpscare, resume ambient
}

function toggleAmbient(enabled) {
    // Control background music
}
```

**C# Interop**:
```csharp
await JS.InvokeVoidAsync("playJumpscare");
await JS.InvokeVoidAsync("toggleAmbient", true);
```

### Audio State Management

- **Autoplay Restrictions**: Audio starts only after user interaction
- **Ambient Control**: Paused during VHS, resumed after
- **Volume Levels**: Individually configurable per effect
- **Error Handling**: Graceful degradation if audio fails

## Video System

### VHS Playback

**Implementation**:
```javascript
function playVHSVideo(videoSrc) {
    // Create/find video element
    // Set source and play
    // Handle completion
}
```

**Integration**:
```csharp
await JS.InvokeVoidAsync("playVHSVideo", daySettings[currentDay].VHSVideo);
```

**Features**:
- Auto-play with fallback controls
- Ambient audio pause/resume
- Skip functionality
- Error handling

## Entity Animation System

### CSS-Based Animation

**Entity Levels**:
```css
.entity-level-0 { opacity: 0; }
.entity-level-1 { transform: scale(0.1) translateX(-200px); }
.entity-level-2 { transform: scale(0.2) translateX(-150px); }
/* ... up to level 6 (jumpscare) */
```

**JavaScript Control**:
```javascript
function updateEntityPosition(approachLevel) {
    const entity = document.getElementById('horror-entity');
    // Remove existing classes
    // Add new level class
    // Trigger screen shake if needed
}
```

**C# Integration**:
```csharp
await JS.InvokeVoidAsync("updateEntityPosition", entityApproachLevel);
```

## Timer Management

### Multiple Timer Types

**Game Timer** (Round countdown):
```csharp
gameTimer = new System.Threading.Timer(async _ => {
    TimerSeconds--;
    if (TimerSeconds <= 0) {
        await TriggerJumpscare();
    }
    StateHasChanged();
}, null, 1000, 1000);
```

**Cursor Timer** (Blinking cursor):
```csharp
cursorTimer = new System.Threading.Timer(async _ => {
    cursorVisible = !cursorVisible;
    StateHasChanged();
}, null, 500, 500);
```

**Entity Timer** (Approach mechanics):
```csharp
entityResetTimer = new System.Threading.Timer(async _ => {
    // Entity retreat logic
}, null, 3000, 3000);
```

**Meme Timers** (Challenge system):
```csharp
memeCountdownTimer = new System.Threading.Timer(async _ => {
    memeTimeRemaining--;
    if (memeTimeRemaining <= 0) {
        await EndMeme(false);
    }
}, null, 1000, 1000);
```

### Resource Management

**Proper Disposal**:
```csharp
public void Dispose()
{
    gameTimer?.Dispose();
    cursorTimer?.Dispose();
    memeStrengthTimer?.Dispose();
    memeCountdownTimer?.Dispose();
    entityResetTimer?.Dispose();
}
```

## Error Handling

### Client-Side Errors

**JavaScript Errors**:
```javascript
try {
    audio.play().catch(e => console.log("Audio play failed:", e));
} catch (e) {
    console.log("Audio error:", e);
}
```

**C# Exceptions**:
```csharp
try {
    await JS.InvokeVoidAsync("someFunction");
} catch (Exception ex) {
    // Handle gracefully
}
```

### Network Errors

**API Calls** (Future):
```csharp
try {
    var response = await Http.GetAsync("/api/game/state");
    if (response.IsSuccessStatusCode) {
        // Process response
    }
} catch (HttpRequestException ex) {
    // Handle network error
}
```

## Performance Considerations

### Bundle Optimization

- **Blazor WebAssembly**: ~2-3MB initial load
- **Asset Compression**: Gzip/Brotli enabled
- **Lazy Loading**: Components loaded on demand
- **Tree Shaking**: Unused code removed

### Runtime Performance

- **Change Detection**: Efficient re-rendering
- **Memory Management**: Proper disposal of resources
- **Audio Pooling**: Pre-loaded audio elements
- **Animation Optimization**: CSS-based animations

### Browser Compatibility

**Supported Browsers**:
- Chrome 90+
- Edge 90+
- Firefox 88+
- Safari 14+

**Feature Detection**:
- Audio playback capabilities
- Video support
- localStorage availability
- WebAssembly support

## Security Considerations

### Client-Side Security

- **Input Validation**: All user input sanitized
- **XSS Prevention**: Razor encoding automatic
- **CORS Configuration**: Proper cross-origin policies

### Data Protection

- **localStorage**: Game progress (non-sensitive)
- **No Server Storage**: Currently client-only
- **Future**: Encrypted database storage

## Scalability

### Current Limitations

- **Single-Player Only**: No server state
- **Client-Heavy**: All logic runs in browser
- **No Persistence**: Data stored locally only

### Future Enhancements

#### Multiplayer Architecture

```
┌─────────────┐    ┌─────────────┐
│   Client    │◄──►│ SignalR Hub │
└─────────────┘    └─────────────┘
                        │
                        ▼
                ┌─────────────┐
                │ Database   │
                │ (Scores,   │
                │  Players)  │
                └─────────────┘
```

#### Database Integration

- **Entity Framework Core**: ORM for data access
- **SQL Server/PostgreSQL**: Relational storage
- **Redis**: Session and cache management

#### API Expansion

- **RESTful Endpoints**: CRUD operations
- **Real-time Updates**: WebSocket connections
- **Authentication**: JWT-based security

## Deployment Architecture

### Development

- **Local Development**: `dotnet run`
- **Hot Reload**: Automatic recompilation
- **Debugging**: Visual Studio debugger

### Production

#### IIS Deployment
```
Internet → IIS → Kestrel → ASP.NET Core App
```

#### Docker Deployment
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:7.0 AS base
# Multi-stage build for optimization
```

#### Cloud Deployment
- **Azure App Service**: PaaS hosting
- **Azure Static Web Apps**: Frontend hosting
- **Azure SignalR Service**: Real-time features

## Monitoring and Logging

### Client-Side Logging

```javascript
console.log("Ambient sound started successfully");
console.log("VHS video error:", e);
```

### Server-Side Logging

```csharp
logger.LogInformation("Game session started for player {Player}", playerName);
logger.LogError(ex, "Failed to save game progress");
```

### Future Monitoring

- **Application Insights**: Performance metrics
- **Error Tracking**: Exception monitoring
- **User Analytics**: Gameplay statistics

## Testing Strategy

### Unit Testing

```csharp
[Test]
public void CalculateRoundPoints_ReturnsCorrectValue()
{
    // Arrange
    var game = new TypingGame();
    game.CurrentDay = 2;
    game.TimerSeconds = 5;

    // Act
    var points = game.CalculateRoundPoints();

    // Assert
    Assert.AreEqual(250, points); // 100*2 + 5*10 + etc.
}
```

### Integration Testing

- **API Testing**: Controller endpoints
- **UI Testing**: Blazor component testing
- **E2E Testing**: Playwright or Selenium

### Performance Testing

- **Load Testing**: Concurrent users
- **Memory Testing**: Long-running sessions
- **Browser Testing**: Cross-browser compatibility

## Future Architecture Evolution

### Phase 1: Enhanced Single-Player

- Database integration for scores
- User accounts and profiles
- Advanced statistics tracking

### Phase 2: Multiplayer Foundation

- SignalR real-time communication
- Room-based matchmaking
- Spectator mode

### Phase 3: Social Features

- Leaderboards and achievements
- Player profiles and customization
- Community features

### Phase 4: Advanced Gameplay

- Custom command packs
- Difficulty modifiers
- Tournament mode

This architecture provides a solid foundation for the current single-player experience while allowing for future expansion into multiplayer and social features. The modular design enables incremental enhancement without major rewrites.

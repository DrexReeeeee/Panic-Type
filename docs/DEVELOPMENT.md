# Development Guide

## Getting Started

### Prerequisites

- **.NET 7.0 SDK** or later
- **Visual Studio 2022** (recommended) or Visual Studio Code
- **Modern web browser** (Chrome, Edge, Firefox, Safari)
- **Git** for version control

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd PanicHorrorGame
   ```

2. **Restore dependencies**
   ```bash
   dotnet restore
   ```

3. **Verify setup**
   ```bash
   dotnet --version  # Should show 7.0 or later
   ```

## Development Workflow

### Running the Application

#### Development Mode (with hot reload)

```bash
# Option 1: Run the server (includes client)
dotnet run --project Server/PanicHorrorGame.Server.csproj

# Option 2: Run client separately (for Blazor dev server)
dotnet run --project Client/PanicHorrorGame.Client.csproj
```

The application will be available at:
- **Server**: `https://localhost:5001`
- **Client (dev server)**: `https://localhost:5000`

#### Production Build

```bash
# Build for production
dotnet publish -c Release

# The client files will be in Server/bin/Release/net7.0/publish/wwwroot
```

### Project Structure

```
PanicHorrorGame/
├── Client/                    # Blazor WebAssembly frontend
│   ├── Pages/                # Razor pages
│   ├── Shared/               # Shared components
│   ├── wwwroot/             # Static assets
│   └── Program.cs           # Client startup
├── Server/                   # ASP.NET Core backend
│   ├── Controllers/         # API endpoints
│   └── Program.cs          # Server startup
├── Shared/                  # Cross-platform code
└── docs/                    # Documentation
```

## Core Components

### Game State Management

The game uses an enum-based state system defined in `Shared/GameState.cs`:

```csharp
public enum GameState
{
    Idle,           // Initial state
    Lobby,          // Player setup
    ThreatIncoming, // Pre-round countdown
    TypingActive,   // Main gameplay
    Meme6_7,       // Cognitive disruption
    FailurePending, // Error state
    Jumpscare,      // Game over
    GameOver,       // Final state
    Resolved       // Round success
}
```

### Main Game Components

#### Index.razor (Start Screen)

Handles player setup, story introduction, and navigation to the game.

**Key Features**:
- Player name input with localStorage persistence
- Game mode selection (solo implemented, multiplayer placeholder)
- Story and instructions display

#### Typing.razor (Main Game)

Contains the core game logic and UI.

**Key Features**:
- Real-time typing input validation
- Timer management with heartbeat audio
- Entity approach mechanics
- Meme challenge system
- Day progression and VHS interludes

## Adding New Features

### 1. New Game State

1. **Add to GameState enum** in `Shared/GameState.cs`:
   ```csharp
   public enum GameState
   {
       // ... existing states
       NewFeatureState
   }
   ```

2. **Implement in Typing.razor**:
   ```csharp
   @if (CurrentState == GameState.NewFeatureState)
   {
       <div class="new-feature-ui">
           <!-- New UI content -->
       </div>
   }
   ```

3. **Add state transitions** in game logic methods.

### 2. New Audio Effect

1. **Add audio file** to `Client/wwwroot/sounds/`

2. **Create HTML audio element** in `index.html`:
   ```html
   <audio id="new-sound">
       <source src="/sounds/new-sound.mp3" type="audio/mpeg">
   </audio>
   ```

3. **Add JavaScript function**:
   ```javascript
   function playNewSound() {
       try {
           var audio = document.getElementById('new-sound');
           audio.currentTime = 0;
           audio.play().catch(e => console.log("New sound failed:", e));
       } catch (e) {
           console.log("New sound error:", e);
       }
   }
   ```

4. **Call from C#**:
   ```csharp
   await JS.InvokeVoidAsync("playNewSound");
   ```

### 3. New CSS Animation

1. **Add keyframes** to `wwwroot/index.html` (inline styles) or `wwwroot/css/app.css`

2. **Apply conditionally** in Razor:
   ```csharp
   <div class="@GetAnimationClass()">Content</div>

   @code {
       private string GetAnimationClass()
       {
           return someCondition ? "new-animation" : "";
       }
   }
   ```

### 4. New Command Type

1. **Extend command pools** in `Typing.razor`:
   ```csharp
   private string[] newCommands = { "command1", "command2", "command3" };
   ```

2. **Modify GenerateCommand()** to include new pool based on conditions.

## Code Style Guidelines

### C# Conventions

- **PascalCase** for classes, methods, properties
- **camelCase** for private fields and parameters
- **Use var** when type is obvious
- **Async/await** for all async operations
- **XML comments** for public methods

```csharp
/// <summary>
/// Calculates points for the current round
/// </summary>
private int CalculateRoundPoints()
{
    int basePoints = 100 * currentDay;
    int speedBonus = Math.Max(0, TimerSeconds) * (10 + (currentDay * 5));

    return basePoints + speedBonus;
}
```

### Razor Syntax

- **@code blocks** for component logic
- **Conditional rendering** with @if/@else
- **Loops** with @foreach
- **Event handlers** with @onclick, @onkeydown, etc.

```razor
<button @onclick="StartGame" class="start-btn">
    @if (isLoading)
    {
        <span>Loading...</span>
    }
    else
    {
        <span>Start Game</span>
    }
</button>
```

### CSS Conventions

- **kebab-case** for class names
- **BEM methodology** for component styling
- **CSS custom properties** for theming
- **Mobile-first** responsive design

```css
.game-terminal {
    background: var(--terminal-bg, #000);
    color: var(--terminal-text, #00ff00);
}

.game-terminal__header {
    border-bottom: 1px solid var(--terminal-border, #00ff00);
}
```

## Testing

### Manual Testing Checklist

#### Gameplay Testing
- [ ] Start screen loads correctly
- [ ] Player name persists across sessions
- [ ] Typing input validation works
- [ ] Timer counts down properly
- [ ] Mistakes trigger correct penalties
- [ ] Day progression functions
- [ ] Audio plays on all interactions
- [ ] Jumpscare triggers on failure
- [ ] Victory screen shows on completion

#### Browser Compatibility
- [ ] Chrome/Edge (primary support)
- [ ] Firefox (full support)
- [ ] Safari (iOS considerations)
- [ ] Mobile browsers (touch input)

#### Audio Testing
- [ ] Autoplay works after user interaction
- [ ] All sound effects play correctly
- [ ] Volume levels are balanced
- [ ] Audio toggle functions
- [ ] Ambient music pauses during VHS

### Performance Testing

#### Memory Usage
- Monitor browser memory during extended play
- Check for memory leaks in long sessions
- Verify proper disposal of resources

#### Rendering Performance
- 60 FPS maintained during animations
- No jank during state transitions
- Smooth entity movement animations

## Debugging

### Common Issues

#### Audio Not Playing
```javascript
// Check browser console for autoplay errors
// Ensure user has interacted with page first
// Verify audio file paths and formats
```

#### State Not Updating
```csharp
// Add StateHasChanged() after state modifications
// Check for async operations missing await
// Verify event handlers are properly bound
```

#### Timer Issues
```csharp
// Ensure timers are disposed in Dispose()
// Check for multiple timer instances
// Verify timer intervals are correct
```

### Debug Tools

#### Browser DevTools
- **Console**: JavaScript errors and logging
- **Network**: Asset loading and API calls
- **Application**: localStorage inspection
- **Performance**: Frame rate and memory analysis

#### Visual Studio Debugging
- **Breakpoints**: Set in C# code
- **Watch windows**: Monitor variable values
- **Immediate window**: Execute debug commands

## Deployment

### Local Deployment

```bash
# Build for release
dotnet publish -c Release

# Run published version
dotnet Server/bin/Release/net7.0/publish/PanicHorrorGame.Server.dll
```

### IIS Deployment

1. **Install .NET Core Hosting Bundle**
2. **Create IIS website** pointing to publish folder
3. **Configure web.config** for static file serving

### Docker Deployment (Future)

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:7.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app/publish

FROM base AS final
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "PanicHorrorGame.Server.dll"]
```

## Contributing

### Pull Request Process

1. **Fork** the repository
2. **Create** a feature branch
3. **Make** your changes
4. **Test** thoroughly
5. **Submit** pull request with description

### Code Review Checklist

- [ ] Code follows style guidelines
- [ ] New features are tested
- [ ] No breaking changes
- [ ] Documentation updated
- [ ] Performance impact assessed

## Future Development

### Planned Features

#### Multiplayer Support
- SignalR integration for real-time communication
- Room-based matchmaking
- Spectator mode for other players' failures

#### Advanced Audio
- Dynamic music based on game state
- Positional audio for entity approach
- User-uploaded sound packs

#### Accessibility
- Screen reader support
- Keyboard-only navigation
- High contrast mode

#### Analytics
- Game completion tracking
- Performance metrics
- Player behavior analysis

### Technical Debt

#### Code Quality
- Extract game logic into separate services
- Implement unit tests
- Add input validation
- Improve error handling

#### Performance
- Optimize bundle size
- Implement lazy loading
- Add service worker for PWA
- Compress assets

#### Architecture
- Separate business logic from UI
- Implement proper state management
- Add API versioning
- Database integration

## Troubleshooting

### Build Issues

**Problem**: `dotnet restore` fails
**Solution**: Check internet connection and NuGet sources

**Problem**: Build succeeds but runtime errors
**Solution**: Verify .NET version and target framework

### Runtime Issues

**Problem**: Page doesn't load
**Solution**: Check browser console for JavaScript errors

**Problem**: Audio doesn't work
**Solution**: Ensure HTTPS and user interaction before audio

**Problem**: Game state corrupted
**Solution**: Clear localStorage and restart

### Development Environment

**Problem**: Hot reload not working
**Solution**: Restart development server

**Problem**: Breakpoints not hit
**Solution**: Ensure debug configuration and symbols loaded

This guide provides the foundation for contributing to and maintaining the Panic-Type Horror Terminal project. Regular updates will be made as the codebase evolves.

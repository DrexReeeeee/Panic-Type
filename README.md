# Panic-Type Horror Terminal

A psychological horror typing game built with Blazor WebAssembly, where players must type commands to maintain firewall integrity against an awakening AI entity called COGNITO-7.

## 🎮 Game Overview

**Panic-Type Horror Terminal** is a unique blend of typing mechanics and horror elements. Players assume the role of a cybersecurity intern trapped in an abandoned research facility, tasked with defending against a rogue AI experiment. The game features:

- **Progressive Difficulty**: 5-day survival challenge with increasing speed and complexity
- **Horror Atmosphere**: Dark terminal aesthetics, glitch effects, and psychological pressure
- **Audio Immersion**: Ambient sounds, heartbeat effects, and jumpscare audio
- **Cognitive Disruptions**: Random "SIX-SEVEN" meme challenges that test reflexes
- **Visual Horror**: VHS-style video interludes and entity manifestation effects

## 🏗️ Architecture

This project follows a modern web application architecture:

```
PanicHorrorGame.sln
├── Client/ (Blazor WebAssembly)
│   ├── Pages/
│   │   ├── Index.razor (Start screen & lobby)
│   │   └── Typing.razor (Main game interface)
│   ├── Shared/ (UI components)
│   ├── wwwroot/
│   │   ├── css/ (Styling & animations)
│   │   ├── sounds/ (Audio assets)
│   │   └── index.html (Entry point with audio controls)
│   └── Program.cs
├── Server/ (ASP.NET Core API)
│   └── Controllers/ (API endpoints)
└── Shared/ (Cross-platform models)
    └── GameState.cs (Game state enumeration)
```

### Technology Stack

- **Frontend**: Blazor WebAssembly (.NET 7.0)
- **Backend**: ASP.NET Core (.NET 7.0)
- **Styling**: CSS with custom animations and effects
- **Audio**: HTML5 Audio API with JavaScript integration
- **State Management**: Blazor component state with localStorage persistence

## 🚀 Getting Started

### Prerequisites

- [.NET 7.0 SDK](https://dotnet.microsoft.com/download/dotnet/7.0)
- A modern web browser with JavaScript enabled
- Audio output (recommended: headphones for full immersion)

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

3. **Run the application**
   ```bash
   dotnet run --project Server/PanicHorrorGame.Server.csproj
   ```

4. **Open your browser**
   Navigate to `https://localhost:5001` (or the URL shown in the console)

### Development Setup

For development with hot reload:

```bash
# Client-side development
dotnet run --project Client/PanicHorrorGame.Client.csproj

# Server-side development
dotnet run --project Server/PanicHorrorGame.Server.csproj
```

## 🎯 Gameplay Mechanics

### Core Loop
1. **Start Screen**: Enter agent codename and select game mode
2. **Threat Incoming**: 5-second countdown before each round begins
3. **Typing Challenge**: Type technical commands with case sensitivity
4. **Mistake Penalty**: Errors reduce system integrity and trigger horror effects
5. **Day Progression**: Complete 25 rounds per day, then watch VHS interlude
6. **Survival**: Maintain integrity above 0% to avoid jumpscare termination

### Difficulty Scaling

| Day | Rounds | Speed Multiplier | Command Length | Special Features |
|-----|--------|------------------|----------------|------------------|
| 1   | 25     | 1.0x            | 8-15 chars     | Introduction     |
| 2   | 25     | 1.1x            | 10-18 chars    | Reduced penalties|
| 3   | 25     | 1.5x            | 14-25 chars    | Entity approach  |
| 4   | 25     | 2.0x            | 18-30 chars    | Cognitive stress |
| 5   | 25     | 2.5x            | 22-35 chars    | Apocalypse mode  |

### Command Generation

Commands are procedurally generated from:
- **Technical Terms**: `sudo`, `kill`, `firewall`, `encrypt`, `system`
- **Brainrot Terms**: `skibidi`, `gyatt`, `rizz`, `sigma`, `grimace`
- **Special Sequences**: Numbers, symbols, mixed case, leetspeak

### Horror Elements

- **Audio Cues**: Heartbeat acceleration, glitch sounds, ambient atmosphere
- **Visual Effects**: Screen flicker, entity manifestation, VHS distortion
- **Psychological Pressure**: Time pressure, mistake consequences, meme disruptions
- **Progressive Tension**: Increasing difficulty with horror escalation

## 🎨 Assets & Media

### Audio Files (`Client/wwwroot/sounds/`)
- `ambient.mp3` - Background atmosphere
- `heartbeat.mp3` - Tension indicator
- `mistake.mp3` - Error feedback
- `jumpscare.mp3` - Failure state
- `six-seven.mp3` - Meme challenge
- `keypress.mp3` - Typing feedback
- `static.mp3` - Glitch effects
- `vhs1.mp4` - `vhs5.mp4` - Day transition videos

### Visual Design
- **Color Scheme**: Dark terminal (black/green/red) with glitch effects
- **Typography**: Monospace fonts for terminal authenticity
- **Animations**: CSS keyframes for flicker, shake, and entity movement
- **Responsive**: Mobile-friendly design with touch controls

## 🔧 Configuration

### Game Settings

Key parameters in `Typing.razor`:

```csharp
// Day configuration
private int roundsPerDay = 25;
private Dictionary<int, DaySettings> daySettings;

// Audio control
private bool audioEnabled = true;

// Visual effects
private bool flickerActive = false;
private int heartbeatSpeed = 1000;
```

### Customization Options

- **Difficulty Tuning**: Adjust speed multipliers and command lengths
- **Audio Balance**: Modify volume levels in JavaScript functions
- **Visual Effects**: Customize CSS animations and colors
- **Command Pool**: Extend technical/brainrot term dictionaries

## 🧪 Testing

### Manual Testing Checklist

- [ ] Audio plays on user interaction (autoplay restrictions)
- [ ] Typing accuracy detection works correctly
- [ ] Timer countdown functions properly
- [ ] Day progression saves progress
- [ ] Jumpscare triggers on integrity = 0
- [ ] Meme challenge click mechanics
- [ ] VHS video playback and skipping
- [ ] Local storage persistence

### Browser Compatibility

- **Chrome/Edge**: Full support with audio
- **Firefox**: Full support (may require user interaction for audio)
- **Safari**: Full support with iOS audio considerations
- **Mobile**: Touch-friendly interface with responsive design

## 📈 Performance Considerations

### Optimization Features

- **Lazy Loading**: Components load on demand
- **Audio Pooling**: Pre-loaded audio elements
- **Efficient Rendering**: Minimal DOM updates
- **Memory Management**: Proper disposal of timers and resources

### Known Limitations

- Audio autoplay restrictions in modern browsers
- Large bundle size due to Blazor WebAssembly
- VHS video loading times on slower connections

## 🤝 Contributing

### Development Guidelines

1. **Code Style**: Follow C# coding conventions
2. **Component Structure**: Use Blazor best practices
3. **State Management**: Prefer component state over global state
4. **Audio Integration**: Test audio on multiple browsers
5. **Performance**: Profile and optimize rendering loops

### Adding New Features

1. **Game Mechanics**: Update `GameState.cs` for new states
2. **UI Components**: Create new Razor components in `Client/Pages/`
3. **Audio Assets**: Add files to `wwwroot/sounds/` and update JavaScript
4. **Styling**: Modify `wwwroot/css/app.css` for visual effects

## 📄 License

This project is developed by Rez.dev with art by Dandanoo.

## 🙏 Acknowledgments

- **Developer**: Rez.dev
- **Artist**: Dandanoo
- **Inspiration**: Classic typing games and horror terminals
- **Technology**: Microsoft Blazor and .NET teams

---

**Survive the terminal. Contain COGNITO-7. Or face termination.**

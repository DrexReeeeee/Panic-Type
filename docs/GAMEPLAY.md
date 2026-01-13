# Gameplay Documentation

## Game Concept

**Panic-Type Horror Terminal** is a psychological horror typing game where players defend against an awakening AI entity through command-line interface challenges. The game combines typing mechanics with horror elements to create tension and immersion.

## Core Gameplay Loop

### 1. Start Screen (Index.razor)

**Purpose**: Player onboarding and game mode selection

**Features**:
- **Story Introduction**: Sets the horror narrative
- **Player Setup**: Agent codename entry with localStorage persistence
- **Game Mode Selection**:
  - Solo Infiltration (implemented)
  - Multi-Agent Ops (placeholder for future)
- **Instructions**: Clear rules and survival protocols
- **Credits**: Developer and artist attribution

**Technical Implementation**:
```csharp
private async Task StartSolo()
{
    if (string.IsNullOrWhiteSpace(playerName))
    {
        showPlayerSetup = true;
        StateHasChanged();
        return;
    }
    await JS.InvokeVoidAsync("localStorage.setItem", "agentName", playerName);
    Navigation.NavigateTo("/typing");
}
```

### 2. Main Game (Typing.razor)

**Purpose**: Core typing challenge with horror elements

**Game States**:
```csharp
private enum GameState
{
    ThreatIncoming,  // 5-second countdown
    TypingActive,    // Command input phase
    Meme6_7,        // Cognitive disruption challenge
    Resolved,        // Round success
    Jumpscare,       // Game over
    VHSPlayback,     // Day transition
    DayComplete,     // Day summary
    Survived         // Victory screen
}
```

## Day-Based Progression

### Day Structure

Each day consists of **25 rounds** with increasing difficulty:

| Day | Theme | Rounds | Speed | Command Length | Special Features |
|-----|-------|--------|-------|----------------|------------------|
| 1 | Introduction | 25 | 1.0x | 8-15 chars | Basic mechanics |
| 2 | Awakening | 25 | 1.1x | 10-18 chars | Reduced penalties |
| 3 | Aggressive | 25 | 1.5x | 14-25 chars | Entity approach |
| 4 | Nightmare | 25 | 2.0x | 18-30 chars | Cognitive stress |
| 5 | Apocalypse | 25 | 2.5x | 22-35 chars | Final challenge |

### Day Configuration

```csharp
private class DaySettings
{
    public int DayNumber { get; set; }
    public int Rounds { get; set; }
    public double SpeedMultiplier { get; set; }
    public int BaseCommandLength { get; set; }
    public int MaxCommandLength { get; set; }
    public int MemeChancePercent { get; set; }
    public int EntityApproachSpeed { get; set; }
    public string? VHSVideo { get; set; }
    public string? DayDescription { get; set; }
}
```

## Command Generation System

### Command Components

Commands are procedurally generated from multiple pools:

#### Technical Commands
```
sudo, kill, access, firewall, encrypt, decrypt, override, protocol,
execute, terminate, system, admin, root, security, breach, quantum,
neural, synapse, cortex, limbic, amygdala, hippocampus
```

#### Brainrot Commands
```
skibidi, tungtung, sahur, gyatt, rizz, sigma, fanum, tax, ohio,
grimace, skibiditoilet, bussin, yapping, chungus, amogus, sus,
imposter, vent, brainrot, cognitive, dissonance, meme, virus
```

#### Modifiers
- **Separators**: `_`, `-`, `.`, `:`, `|`, `~`, `#`, `@`, `%`, `^`
- **Numbers**: Random digits (100-999)
- **Special Sequences**: `666`, `777`, `420`, `69`, `1337`
- **Case Mixing**: Random uppercase/lowercase (Day 3+)
- **Symbols**: `!@#$%^&*()` (Day 4+)
- **Leetspeak**: `a→4`, `e→3`, `i→1`, `o→0`, `s→5` (Day 5)

### Generation Algorithm

```csharp
private string GenerateCommand()
{
    // Select command pool (technical vs brainrot)
    bool useBrainrot = random.Next(100) < brainrotChance;

    // Determine parts count based on day
    int parts = currentDay <= 2 ? random.Next(1, 3) : random.Next(2, 5);

    // Build command with separators
    for (int i = 0; i < parts; i++)
    {
        command += commandPool[random.Next(commandPool.Length)];
        if (i < parts - 1)
            command += separators[random.Next(separators.Length)];
    }

    // Apply modifiers based on day
    ApplyModifiers(command, currentDay);
}
```

## Scoring System

### Round Points Calculation

```csharp
private int CalculateRoundPoints()
{
    int basePoints = 100 * currentDay;
    int speedBonus = Math.Max(0, TimerSeconds) * (10 + (currentDay * 5));
    int difficultyBonus = currentRoundInDay * (20 * currentDay);
    int accuracyBonus = (systemIntegrity > 70) ? (50 * currentDay) : 0;

    return basePoints + speedBonus + difficultyBonus + accuracyBonus;
}
```

**Components**:
- **Base Points**: 100 × current day
- **Speed Bonus**: Remaining seconds × (10 + 5×day)
- **Difficulty Bonus**: Round number × (20×day)
- **Accuracy Bonus**: 50×day if integrity > 70%

### System Integrity

**Starting Value**: 100%

**Mistake Penalties** (by day):
- **Day 1-2**: -10% per mistake
- **Day 3-5**: -10% per mistake (scaled)

**Special Penalties**:
- **Meme Failure**: -15% + (5×day)
- **Entity Proximity**: Additional psychological pressure

**Recovery**:
- **Meme Success**: +5% integrity
- **Consecutive Successes**: Entity retreat (temporary relief)

## Horror Elements

### Audio System

**Ambient Audio**:
- **Background**: Continuous atmospheric sound
- **Dynamic Control**: Paused during VHS, resumed after

**Sound Effects**:
- **Heartbeat**: Accelerates in final 5 seconds
- **Mistake**: Glitch and static sounds
- **Jumpscare**: High-intensity failure audio
- **Keypress**: Typing feedback
- **Meme Challenge**: "SIX-SEVEN" audio cue

### Visual Horror

**Terminal Aesthetics**:
- **Color Scheme**: Green text on black, red for alerts
- **Glitch Effects**: Screen flicker on mistakes
- **Entity Manifestation**: Pixelated horror entity approaches

**Entity Animation Levels**:
```css
.entity-level-0 { opacity: 0; }
.entity-level-1 { transform: scale(0.1) translateX(-200px); }
.entity-level-2 { transform: scale(0.2) translateX(-150px); }
.entity-level-3 { transform: scale(0.3) translateX(-100px); }
.entity-level-4 { transform: scale(0.5) translateX(-50px); } /* Screen shake */
.entity-level-5 { transform: scale(0.7) translateX(-25px); } /* Intense shake */
.entity-level-6 { transform: scale(1.0) translateX(0); } /* Jumpscare */
```

### Cognitive Disruptions

**SIX-SEVEN Meme Challenge**:
- **Trigger**: Random during typing rounds (day-based probability)
- **Mechanics**: Click anywhere rapidly to build strength
- **Duration**: 5-12 seconds (increases with day)
- **Consequences**:
  - **Success**: +5% integrity, +50×day points
  - **Failure**: -15%-(5×day) integrity, error trigger

**VHS Interludes**:
- **Purpose**: Day transitions and narrative progression
- **Content**: Pre-rendered videos (vhs1.mp4 through vhs5.mp4)
- **Controls**: Auto-play with skip option
- **Audio**: Ambient music pauses during playback

## Timer System

### Round Timer

**Base Time**: 15 seconds (Days 1-2), 20 seconds (Days 3-5)

**Calculation**:
```csharp
private int CalculateRoundTime()
{
    int baseTime = currentDay >= 3 ? 20 : 15;
    return Math.Max(8, baseTime - (Math.Max(0, currentDay - 2)));
}
```

**Speed Multiplier**: Applied to typing speed, not timer

### Threat Timer

**Duration**: 5 seconds before each round
**Purpose**: Build tension before command appears
**Visual**: Progress bar countdown
**Audio**: None (silent anticipation)

## Input Handling

### Typing Mechanics

**Case Sensitivity**: All commands require exact case matching
**Real-time Validation**: Input checked character-by-character
**Error Detection**: Immediate mistake penalty and visual feedback

```csharp
private async Task OnInputChanged(ChangeEventArgs e)
{
    string newInput = e.Value?.ToString() ?? "";

    if (!string.IsNullOrEmpty(newInput) && newInput.Length > UserInput.Length)
    {
        bool hasError = CheckForErrors(newInput, CurrentCommand);
        if (hasError)
        {
            await TriggerError();
        }
    }

    UserInput = newInput;

    if (UserInput == CurrentCommand)
    {
        await CompleteRound();
    }
}
```

### Special Inputs

**Enter Key**: Completes round if command is correct
**Escape Key**: Returns to menu (global hotkey)
**Tab Key**: Prevented (terminal behavior)

## Persistence

### Local Storage

**Player Data**:
- Agent codename
- Game progress (day, round, score, integrity)

**Session Data**:
- Last score
- Final score (completion)

```csharp
private async Task SaveProgress()
{
    var progress = new
    {
        player = playerName,
        currentDay = currentDay,
        currentRound = currentRoundInDay,
        totalScore = totalPoints,
        integrity = systemIntegrity,
        timestamp = DateTime.UtcNow
    };

    await JS.InvokeVoidAsync("localStorage.setItem", "gameProgress",
        System.Text.Json.JsonSerializer.Serialize(progress));
}
```

## Game Over Conditions

### Failure States

1. **Integrity Depletion**: System integrity reaches 0%
2. **Timer Expiration**: Round timer reaches 0 without completion
3. **Jumpscare Sequence**:
   - Entity reaches level 6
   - Screen shake and red flash
   - Failure message display
   - Return to menu option

### Victory Condition

**Completion**: Successfully finish all 5 days (125 rounds total)
**Reward**: "You Survived!" screen with final statistics

## Accessibility

### Audio Considerations

- **Autoplay Restrictions**: Audio starts only after user interaction
- **Volume Control**: Individual sound effect volumes
- **Audio Toggle**: Complete audio disable option

### Visual Accessibility

- **High Contrast**: Terminal color scheme
- **Font Size**: Monospace font for readability
- **Animation Control**: CSS-based effects (respects user preferences)

### Input Accessibility

- **Keyboard Only**: No mouse required for gameplay
- **Clear Focus**: Input field auto-focused
- **Error Feedback**: Immediate visual and audio feedback

## Balancing Philosophy

### Difficulty Curve

- **Gentle Start**: Day 1 teaches mechanics
- **Forgiving Middle**: Day 2 reduces penalties
- **Progressive Challenge**: Days 3-5 increase pressure
- **Climactic End**: Day 5 maximum difficulty

### Psychological Pressure

- **Time Pressure**: Accelerating timers
- **Mistake Consequences**: Immediate penalties
- **Entity Threat**: Visual approach creates urgency
- **Audio Tension**: Heartbeat and ambient sounds

### Replayability

- **Procedural Generation**: Different commands each playthrough
- **Random Events**: Meme challenges at varying times
- **Scoring System**: Encourages speed and accuracy
- **Multiple Endings**: Different failure points

## Future Gameplay Features

### Planned Enhancements

- **Multiplayer Mode**: Real-time co-op survival
- **Custom Commands**: Player-submitted command pools
- **Difficulty Modes**: Casual, Normal, Nightmare
- **Achievement System**: Unlockable content
- **Leaderboard**: Global high scores

### Technical Improvements

- **Anti-Cheat**: Input validation and timing checks
- **Performance**: Optimized rendering for lower-end devices
- **Mobile Support**: Touch-optimized interface
- **Offline Mode**: Complete browser-based experience

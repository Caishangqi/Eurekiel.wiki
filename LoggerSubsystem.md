# LoggerSubsystem

The **LoggerSubsystem** is a core component of the Eurekiel Engine that provides comprehensive logging functionality for debugging, monitoring, and runtime information display. It offers multiple output targets, configurable log levels, and Minecraft-style log file management.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Log Appenders](#log-appenders)
- [File Management](#file-management)
- [Performance Considerations](#performance-considerations)
- [Best Practices](#best-practices)

## Overview

The LoggerSubsystem implements a flexible, multi-target logging system that supports:
- **Console Output**: Colored terminal output with ANSI color support
- **DevConsole Integration**: In-game console display with color-coded messages
- **File Logging**: Automatic file rotation with date-based archiving
- **Configurable Filtering**: Category-based and level-based log filtering
- **Thread Safety**: Safe logging from multiple threads

## Features

### Core Features
- ✅ **Multiple Log Levels**: TRACE, DEBUG, INFO, WARNING, ERROR, FATAL
- ✅ **Category-based Logging**: Organize logs by system (Engine, Game, Renderer, etc.)
- ✅ **Multiple Output Targets**: Console, DevConsole, and file output simultaneously
- ✅ **YAML Configuration**: Easy configuration through `module.yml`
- ✅ **Automatic File Rotation**: Minecraft-style log management
- ✅ **Thread-Safe Operations**: Mutex-protected appender management
- ✅ **Elegant API**: Function-based logging with template overloading

### Advanced Features
- 🔄 **Log File Rotation**: `latest.log` + date-based archives
- 🎨 **Color Support**: ANSI colors for console and DevConsole
- 📊 **Performance Optimized**: Early level filtering to avoid unnecessary work
- 🛡️ **Error Resilient**: Graceful handling of logging failures
- ⚙️ **Runtime Configuration**: Dynamic log level adjustment

## Architecture

### Class Hierarchy

```
EngineSubsystem
    └── LoggerSubsystem
            ├── LoggerConfig (configuration)
            ├── LogFileManager (file operations)
            └── ILogAppender[] (output targets)
                    ├── ConsoleAppender
                    ├── DevConsoleAppender
                    └── FileAppender
```

### Key Components

| Component | Purpose | Description |
|-----------|---------|-------------|
| `LoggerSubsystem` | Main logging system | Manages appenders, processes log messages |
| `LoggerConfig` | Configuration management | Stores all logging settings and preferences |
| `LogFileManager` | File operations | Handles log rotation, directory management |
| `ILogAppender` | Output interface | Abstract base for all output targets |
| `LogMessage` | Message container | Stores timestamp, level, category, and content |

## Configuration

### YAML Configuration (module.yml)

```yaml
moduleConfig:
  logger:
    # Basic Settings
    globalLogLevel: INFO                    # Global minimum log level
    enableFileLogging: true                 # Enable/disable file output
    enableConsoleLogging: true              # Enable/disable console output
    enableDevConsoleLogging: true           # Enable/disable DevConsole output
    
    # File Configuration
    logDirectory: .enigma/logs              # Relative to working directory
    latestLogFileName: latest.log           # Current session log file
    enableLogRotation: true                 # Enable automatic rotation
    maxLogFiles: 10                         # Keep last N archived logs
    
    # Display Configuration
    enableConsoleColors: true               # ANSI colors in console
    includeTimestamp: true                  # Show timestamps
    includeThreadId: false                  # Show thread IDs
    includeFrameNumber: true                # Show frame numbers
    includeCategory: true                   # Show log categories
    
    # Advanced Settings
    flushImmediately: false                 # Flush after every log (slow)
    
    # Category-specific Log Levels
    categoryLogLevels:
      Engine: INFO                          # Engine subsystem logs
      Renderer: WARN                        # Renderer logs (warnings+)
      Audio: INFO                           # Audio subsystem logs
      Game: DEBUG                           # Game logic logs (debug+)
      Network: ERROR                        # Network logs (errors only)
```

### Default Configuration

When no configuration is found, the system uses these defaults:

```cpp
LoggerConfig defaultConfig;
defaultConfig.globalLogLevel = LogLevel::INFO;
defaultConfig.enableFileLogging = true;
defaultConfig.logDirectory = ".enigma/logs";
defaultConfig.latestLogFileName = "latest.log";
defaultConfig.enableLogRotation = true;
defaultConfig.maxLogFiles = 10;
```

## Usage

### Basic Logging

```cpp
#include "Engine/Core/Logger/LoggerAPI.hpp"

// Simple logging
LogInfo("Game", "Player spawned at position (10, 20)");
LogWarn("Engine", "Low memory warning");
LogError("Renderer", "Failed to load texture: missing_texture.png");

// Formatted logging
LogInfo("Game", "Player health: %d/%d", currentHealth, maxHealth);
LogDebug("Physics", "Collision detected between %s and %s", obj1.name, obj2.name);
```

### Category-based Logging

```cpp
// Predefined category functions
LogEngineInfo("Subsystem initialized successfully");
LogGameDebug("AI state machine updated");
LogRendererWarn("Shader compilation warning");
LogAudioError("Sound file not found");

// Custom categories
LogInfo("Networking", "Connected to server at %s:%d", serverIP, port);
LogError("Database", "Failed to save player data");
```

### Advanced Usage

```cpp
// Direct subsystem access
LoggerSubsystem* logger = GEngine->GetLogger();
if (logger) {
    logger->SetCategoryLogLevel("MySystem", LogLevel::TRACE);
    logger->Log(LogLevel::FATAL, "CriticalSystem", "System failure detected!");
}

// Conditional logging
if (logger->GetEffectiveLogLevel("Performance") <= LogLevel::DEBUG) {
    LogDebug("Performance", "Frame time: %.2fms", frameTime);
}
```

## API Reference

### Primary Functions

| Function | Description | Example |
|----------|-------------|---------|
| `LogTrace(category, message)` | Detailed debugging info | `LogTrace("AI", "Pathfinding step")` |
| `LogDebug(category, message)` | Debug information | `LogDebug("Game", "Variable updated")` |
| `LogInfo(category, message)` | General information | `LogInfo("Engine", "System started")` |
| `LogWarn(category, message)` | Warning messages | `LogWarn("Audio", "Volume too high")` |
| `LogError(category, message)` | Error conditions | `LogError("File", "Cannot read config")` |
| `LogFatal(category, message)` | Critical failures | `LogFatal("Engine", "Out of memory")` |

### Formatted Logging

All logging functions support printf-style formatting:

```cpp
LogInfo("Game", "Score: %d, Time: %.1f", score, gameTime);
LogError("Network", "Connection failed: %s (code: %d)", errorMsg, errorCode);
```

### Category Convenience Functions

```cpp
// Engine subsystem
LogEngineTrace("message");
LogEngineDebug("message"); 
LogEngineInfo("message");
LogEngineWarn("message");
LogEngineError("message");

// Game logic
LogGameTrace("message");
LogGameDebug("message");
LogGameInfo("message");
LogGameWarn("message");
LogGameError("message");

// Renderer
LogRendererTrace("message");
LogRendererDebug("message");
LogRendererInfo("message");
LogRendererWarn("message");
LogRendererError("message");

// Audio
LogAudioTrace("message");
LogAudioDebug("message");
LogAudioInfo("message");
LogAudioWarn("message");
LogAudioError("message");
```

## Log Appenders

### Console Appender

Outputs logs to the standard console with ANSI color support.

**Features:**
- Cross-platform color support (Windows/Unix)
- Automatic color detection
- Formatted timestamps and categories

**Sample Output:**
```
[2025-08-18 16:30:45] [INFO ] [Engine] Logger system initialized
[2025-08-18 16:30:45] [WARN ] [Audio ] Volume level exceeds safe threshold
[2025-08-18 16:30:45] [ERROR] [File  ] Failed to load configuration
```

### DevConsole Appender

Integrates with the engine's in-game developer console.

**Features:**
- Color-coded messages using engine's color system
- Real-time in-game log display
- Scrollable message history

**Color Mapping:**
- **TRACE**: Gray
- **DEBUG**: Light Gray
- **INFO**: White
- **WARNING**: Yellow
- **ERROR**: Orange
- **FATAL**: Red

### File Appender

Writes logs to files with automatic rotation.

**Features:**
- Automatic file creation and directory setup
- Thread-safe file writing
- Auto-flush for important messages (WARNING+)
- UTF-8 encoding support

## File Management

### Log Rotation (Minecraft-style)

The system implements Minecraft-style log file management:

```
Run/.enigma/logs/
├── latest.log              # Current session
├── 2025-08-18.log         # Yesterday's archive
├── 2025-08-17.log         # Day before archive
├── 2025-08-16.log         # Older archive
└── ...
```

### Rotation Process

1. **Application Start**: Check if `latest.log` exists
2. **If Exists**: Move to `YYYY-MM-DD.log` format
3. **If Conflict**: Add time suffix (`YYYY-MM-DD_HH-MM-SS.log`)
4. **Cleanup**: Remove old logs beyond `maxLogFiles` limit
5. **Create New**: Start fresh `latest.log`

### File Structure

Each log entry follows this format:
```
[TIMESTAMP] [LEVEL] [CATEGORY] MESSAGE
[2025-08-18 16:30:45.123] [INFO ] [Engine] Subsystem initialized
```

## Performance Considerations

### Optimization Features

1. **Early Level Filtering**: Messages below threshold are filtered before processing
2. **Lazy Formatting**: Printf formatting only occurs for messages that will be logged
3. **Minimal Allocations**: Efficient string handling and reused buffers
4. **Thread-Safe Design**: Lock-free fast paths where possible

### Performance Tips

```cpp
// ✅ Good: Early level check avoids expensive operations
if (logger->GetEffectiveLogLevel("Physics") <= LogLevel::DEBUG) {
    LogDebug("Physics", "Expensive calculation result: %f", ExpensiveCalculation());
}

// ❌ Avoid: Always calls expensive function
LogDebug("Physics", "Result: %f", ExpensiveCalculation());

// ✅ Good: Use appropriate log levels
LogTrace("Performance", "Minor debug info");      // Only in verbose mode
LogInfo("Game", "Important game state change");   // Always shown

// ❌ Avoid: Wrong level usage
LogInfo("Performance", "Frame tick");             // Too verbose for INFO
LogError("Game", "Player moved");                 // Not an error
```

## Best Practices

### 1. Choose Appropriate Log Levels

| Level | When to Use | Example |
|-------|-------------|---------|
| **TRACE** | Very detailed debugging | Function entry/exit, loop iterations |
| **DEBUG** | Development debugging | Variable states, algorithm steps |
| **INFO** | Important events | System startup, user actions |
| **WARNING** | Recoverable problems | Missing optional files, deprecated usage |
| **ERROR** | Error conditions | Failed operations, invalid data |
| **FATAL** | Critical failures | Out of memory, system corruption |

### 2. Use Meaningful Categories

```cpp
// ✅ Good: Clear, hierarchical categories
LogInfo("Engine.Audio", "Sound system initialized");
LogWarn("Game.AI", "Pathfinding timeout for enemy #123");
LogError("Renderer.Shader", "Failed to compile vertex shader");

// ❌ Avoid: Vague or inconsistent categories
LogInfo("Stuff", "Something happened");
LogWarn("error", "This is actually a warning");
```

### 3. Write Descriptive Messages

```cpp
// ✅ Good: Specific, actionable information
LogError("FileSystem", "Cannot open config file '%s': %s", filepath, strerror(errno));
LogWarn("Memory", "Texture cache at 85%% capacity (%zu/%zu MB)", used, total);

// ❌ Avoid: Vague or unhelpful messages
LogError("FileSystem", "Error occurred");
LogWarn("Memory", "Memory issue");
```

### 4. Performance-Conscious Logging

```cpp
// ✅ Good: Conditional expensive operations
#ifdef ENGINE_DEBUG_LOGGING
    LogDebug("Renderer", "Mesh data: %s", mesh.ToDebugString().c_str());
#endif

// ✅ Good: Use category-specific levels
logger->SetCategoryLogLevel("Performance", LogLevel::WARNING);  // Reduce noise

// ❌ Avoid: Always-expensive operations
LogDebug("Renderer", "Mesh: %s", GenerateExpensiveDebugString().c_str());
```

### 5. Error Handling

```cpp
// ✅ Good: Log errors with context
try {
    LoadTexture(filename);
} catch (const std::exception& e) {
    LogError("Renderer", "Failed to load texture '%s': %s", filename, e.what());
    // Handle error appropriately
}

// ✅ Good: Progressive error reporting
if (!ValidateInput(data)) {
    LogWarn("Input", "Input validation failed, using defaults");
    data = GetDefaultData();
}
```

---

## Integration Notes

The LoggerSubsystem is automatically initialized by the Engine during startup with **highest priority** (100) to ensure logging is available for all other subsystems. Configuration is loaded from `module.yml` during the `Initialize()` phase, and default appenders are created during `Startup()`.

For more information about engine subsystems, see the [Engine Architecture Documentation](Engine-Architecture.md).
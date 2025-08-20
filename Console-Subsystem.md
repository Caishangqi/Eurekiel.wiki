# Console Subsystem

## Overview

Eurekiel Engine provides a comprehensive dual-console system that combines traditional in-game development console with a modern external console window, offering developers flexible debugging and interaction capabilities during development and runtime.

## Architecture

The Console System consists of two main components:

### 1. **DevConsole** (In-Game Console)
- **Purpose**: Traditional overlay console rendered within the game
- **Activation**: Press `~` (tilde) key to toggle visibility
- **Integration**: Fully integrated with game renderer and input system
- **Use Cases**: Quick debugging, in-game command execution, development overlays

### 2. **External Console** (Native Windows Console)
- **Purpose**: Native Windows console window for enhanced productivity
- **Activation**: Press `\` (backslash) key to show/focus window
- **Integration**: Separate native window with full Windows console features
- **Use Cases**: Complex command execution, log monitoring, production debugging

## Features Comparison

| Feature | DevConsole | External Console |
|---------|------------|------------------|
| **Input Method** | Game window focus required | Independent console focus |
| **Display** | Game overlay (rendered) | Native Windows console |
| **History Navigation** | ✅ Up/Down arrows | ✅ Up/Down arrows |
| **Copy/Paste** | ✅ Ctrl+V support | ✅ Ctrl+V support |
| **Scrollback** | Limited by renderer | ✅ Full Windows scrolling |
| **Color Support** | ✅ Full color rendering | ✅ ANSI colors + VT sequences |
| **Background Operation** | Requires game focus | ✅ Independent operation |
| **Log Persistence** | Memory only | ✅ File logging available |

## Console Output Routing

The system intelligently routes output based on build configuration and environment:

### Debug Mode (IDE Development)
```
Logger Output → IDE Console (OutputDebugString)
DevConsole Commands → DevConsole Display + External Console Mirror
External Console Input → DevConsole Execution → IDE Console Output
```

### Release Mode (Standalone)
```
Logger Output → External Console Window
DevConsole Commands → DevConsole Display + External Console Mirror  
External Console Input → DevConsole Execution → External Console Output
```

## Configuration

Console behavior is configured via `Run/.enigma/config/console.yml`:

```yaml
console:
  enabled: true
  
  # Output routing modes
  output_mode: "auto"  # auto | ide_only | external_only | both
  
  external_console:
    enabled: true
    ansi_colors: true
    startup_visible: false
    
    window:
      title: "Eurekiel Engine Console"
      width: 120
      height: 30
      
    input:
      capture_when_focused: true
      toggle_key: true
      
    history:
      max_commands: 1000
      save_to_file: true
      file_path: ".enigma/logs/console_history.log"
      
    windows:
      allocate_new_console: true
      enable_vt_processing: true
      close_app_on_console_close: true
```

## Key Bindings

### Global Hotkeys
- **`~`** : Toggle DevConsole visibility
- **`\`** : Show/Focus External Console window

### DevConsole (when active)
- **Enter** : Execute command
- **Escape** : Close DevConsole
- **Up/Down** : Navigate command history
- **Left/Right** : Move cursor
- **Home/End** : Jump to line start/end
- **Backspace/Delete** : Edit command
- **Ctrl+V** : Paste from clipboard

### External Console (when focused)
- **Enter** : Execute command (forwarded to DevConsole)
- **Up/Down** : Navigate command history (independent of DevConsole)
- **Ctrl+V** : Paste from clipboard
- **Mouse Scroll** : Scroll through output history
- **Ctrl+C** : Copy selected text (native Windows behavior)

## Built-in Commands

Both consoles support the following built-in commands:

### Core Commands
```
help                 - Display all registered commands
clear                - Clear console output  
quit                 - Exit application
colors               - Test color output capabilities
```

### Development Commands  
```
show                 - Show console information
hide                 - Hide External Console window
history              - Display command history
echo <text>          - Echo text to console output
```

### System Information
```
version              - Display engine version
config               - Show console configuration
debug                - Toggle debug output modes
```

## Usage Examples

### Basic Command Execution
```
> help
Registered Commands
clear
colors  
help
quit
echo

> echo Hello World
Hello World

> colors
Testing color support...
[Displays colored text output]
```

### History Navigation
```
# Execute some commands
> help
> clear  
> echo test

# Use Up arrow to navigate back through:
# echo test ← (Up once)
# clear    ← (Up twice) 
# help     ← (Up three times)

# Use Down arrow to navigate forward
# Or press Down when at oldest to clear input
```

### Configuration Commands
```
> config
Console Configuration:
  Output Mode: auto
  External Console: enabled
  ANSI Colors: enabled
  History File: .enigma/logs/console_history.log
  Max History: 1000 commands
```

## Advanced Features

### Command History Persistence
- Commands are automatically saved to `.enigma/logs/console_history.log`
- History persists between application sessions
- Maximum 1000 commands (configurable)
- Independent history for External Console and DevConsole

### Color Support
- **DevConsole**: Full RGBA color support via renderer
- **External Console**: ANSI escape sequences and VT100 colors
- Automatic color capability detection
- Fallback for environments without color support

### Clipboard Integration
- **Ctrl+V** works in both consoles
- Full Unicode text support
- Multi-line paste support with automatic command splitting

### Logging Integration  
- Console output automatically integrates with Logger system
- Configurable log levels and categories
- File output routing for External Console
- IDE integration for development environments

## Best Practices

### Development Workflow
1. **Use DevConsole** for quick in-game debugging
2. **Use External Console** for complex command sequences
3. **Monitor External Console** for continuous log output
4. **Use History** to repeat frequently used commands

### Performance Considerations
- External Console input only processed when window has focus
- DevConsole rendering is skipped when hidden
- History persistence occurs on application shutdown
- Log output routing optimized for each environment

### Debugging Tips
```bash
# View console status
> show

# Test input/output routing  
> echo "Testing console output"

# Check color support
> colors

# Monitor command execution
> debug toggle
```

## Environment-Specific Behavior

### JetBrains Rider IDE
- **Debug Mode**: Output routes to IDE Console window
- **Run Mode**: Output routes to External Console window  
- **Input**: External Console provides independent input capability
- **Debugging**: Full integration with IDE debugging workflow

### Standalone Execution  
- **All Output**: Routes to External Console window
- **Full Features**: Complete console functionality available
- **Performance**: Optimized for production use
- **Logging**: File-based logging and history persistence

### Command Line Execution
- **Console Inheritance**: Uses existing console if available
- **New Console**: Allocates new console if needed  
- **Pipe Support**: Compatible with command line pipes and redirection

## Troubleshooting

### Common Issues

**Console Not Responding to Input:**
- Ensure External Console window has focus (click on it)
- Check if game window is capturing all input events
- Verify console is enabled in configuration

**Colors Not Displaying:**
- Check terminal ANSI color support
- Verify `ansi_colors: true` in configuration
- Test with `colors` command

**History Not Persisting:**
- Check write permissions to `.enigma/logs/` directory
- Ensure `save_to_file: true` in configuration
- Verify application shutdown is clean (not forced termination)

**Output Not Visible:**
- Check `output_mode` setting in configuration
- Verify logger configuration and levels
- Test with simple `echo` command

### Debug Information
Enable debug output to troubleshoot issues:
```yaml
console:
  debug_mode: true        # Enable additional debug output
  log_level: debug        # Show all console system messages
```

## Integration with Game Systems

### Event System Integration
- Console commands integrated with engine EventSystem
- Custom command registration via event callbacks
- Command argument parsing and validation

### Logger System Integration  
- Automatic output routing based on configuration
- Log level filtering and categorization
- File output with rotation and archiving

### Resource System Integration
- Console configuration loaded via ResourceSubsystem
- Hot-reload support for configuration changes
- Asset path resolution for console resources

## API Reference

### ConsoleSubsystem Class
```cpp
class ConsoleSubsystem : public EngineSubsystem {
public:
    // Lifecycle
    bool Initialize() override;
    void Startup() override; 
    void Update(float deltaTime) override;
    void Shutdown() override;
    
    // Console Control
    void SetVisible(bool visible);
    bool IsVisible() const;
    bool IsExternalConsoleActive() const;
    
    // Output Methods
    void WriteLine(const std::string& text, LogLevel level = LogLevel::INFO);
    void WriteLineColored(const std::string& text, const Rgba8& color);
    void WriteFormatted(LogLevel level, const char* format, ...);
    
    // Configuration
    const ConsoleConfig& GetConfig() const;
    void SetConfig(const ConsoleConfig& config);
};
```

### DevConsole Class
```cpp  
class DevConsole {
public:
    // Lifecycle
    void Startup();
    void Shutdown(); 
    void BeginFrame();
    void EndFrame();
    
    // Command Execution
    void Execute(const std::string& command, bool echoCommand = true);
    void AddLine(const Rgba8& color, const std::string& text);
    
    // Console Control
    void ToggleOpen();
    bool IsOpen();
    DevConsoleMode GetMode() const;
    void SetMode(DevConsoleMode mode);
    
    // Command Registration
    void RegisterCommand(const std::string& command, 
                        const std::string& description, 
                        EventCallbackFunction callback);
};
```

## Conclusion

The Eurekiel Console System provides a powerful and flexible debugging environment that adapts to different development and deployment scenarios. By combining traditional in-game console functionality with modern external console capabilities, developers can choose the most appropriate tool for their current task while maintaining a consistent command interface across both environments.

The intelligent output routing, comprehensive history management, and deep integration with engine systems make the Console System an essential tool for Eurekiel Engine development and debugging workflows.
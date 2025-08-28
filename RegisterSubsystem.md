# RegisterSubsystem

The **RegisterSubsystem** is a powerful registry management system inspired by Minecraft Neoforge's Registry system. It provides type-safe registration and retrieval of game objects such as blocks, items, entities, recipes, and any other registrable content.

## Overview

The RegisterSubsystem manages multiple registries for different types of objects, allowing developers to register, organize, and retrieve game content efficiently. Similar to Minecraft's modding framework, it supports namespacing to prevent conflicts between different mods or content sources.

## Key Features

- **Type-safe Registration**: Uses C++ templates to ensure type safety at compile time
- **Namespace Support**: Organize content with namespaces (e.g., `game:stone`, `engine:dirt`)  
- **Thread-safe Operations**: Optional thread safety for multi-threaded environments
- **Event System Integration**: Fires events when items are registered/unregistered
- **Multiple Registry Types**: Support for any class that implements `IRegistrable`
- **Bulk Operations**: Retrieve all items, filter by namespace, etc.

## Architecture

The RegisterSubsystem consists of several key components:

### Core Interfaces

- **`IRegistrable`**: Base interface for all registrable objects
- **`IRegistry`**: Type-erased registry interface  
- **`Registry<T>`**: Type-safe registry implementation
- **`RegistrationKey`**: Unique identifier combining namespace and name

### Key Classes

- **`RegisterSubsystem`**: Main subsystem managing all registries
- **`RegisterConfig`**: Configuration structure for the subsystem

## Usage

### Basic Setup

```cpp
#include "Engine/Register/RegisterSubsystem.hpp"

// Create and configure RegisterSubsystem
RegisterConfig config;
config.enableEvents = true;
config.threadSafe = true;
config.enableNamespaces = true;

auto registerSubsystem = std::make_unique<RegisterSubsystem>(config);
GEngine->RegisterSubsystem(std::move(registerSubsystem));
```

### Creating Registrable Classes

All registrable classes must inherit from `IRegistrable`:

```cpp
#include "Engine/Register/IRegistrable.hpp"

class GameBlock : public enigma::core::IRegistrable
{
public:
    GameBlock(const std::string& name, int hardness, bool transparent = false)
        : m_name(name), m_hardness(hardness), m_transparent(transparent) {}

    // Required interface implementation
    const std::string& GetRegistryName() const override { return m_name; }
    const std::string& GetNamespace() const override { return m_namespace; }
    
    // Game-specific methods
    int GetHardness() const { return m_hardness; }
    bool IsTransparent() const { return m_transparent; }
    void SetNamespace(const std::string& ns) { m_namespace = ns; }

private:
    std::string m_name;
    std::string m_namespace = "game";
    int m_hardness;
    bool m_transparent;
};
```

### Registration Examples

```cpp
auto* registerSubsystem = GEngine->GetSubsystem<RegisterSubsystem>();

// Create registrable objects
auto stone = std::make_shared<GameBlock>("stone", 3, false);
auto glass = std::make_shared<GameBlock>("glass", 1, true);
auto dirt = std::make_shared<GameBlock>("dirt", 2, false);

// Register with different naming patterns
registerSubsystem->RegisterItem<GameBlock>("stone", stone);                    // Simple name
registerSubsystem->RegisterItem<GameBlock>("game", "glass", glass);           // Namespace + name
registerSubsystem->RegisterItem<GameBlock>("engine", "dirt", dirt);           // Different namespace

// Using RegistrationKey directly
RegistrationKey key("mod", "custom_block");
registerSubsystem->RegisterItem<GameBlock>(key, customBlock);
```

### Retrieval Examples

```cpp
// Retrieve by simple name
auto stone = registerSubsystem->GetItem<GameBlock>("stone");

// Retrieve by namespace and name
auto glass = registerSubsystem->GetItem<GameBlock>("game", "glass");

// Retrieve using RegistrationKey
RegistrationKey key("engine", "dirt");
auto dirt = registerSubsystem->GetItem<GameBlock>(key);

// Check if retrieval was successful
if (stone) {
    std::cout << "Stone hardness: " << stone->GetHardness() << std::endl;
}
```

### Registry Management

```cpp
// Get registry for specific type
auto* blockRegistry = registerSubsystem->GetRegistry<GameBlock>();
if (blockRegistry) {
    std::cout << "Total blocks: " << blockRegistry->GetRegistrationCount() << std::endl;
    
    // Get all blocks
    auto allBlocks = blockRegistry->GetAll();
    for (const auto& block : allBlocks) {
        std::cout << "Block: " << block->GetRegistryName() << std::endl;
    }
    
    // Get blocks by namespace
    auto gameBlocks = blockRegistry->GetByNamespace("game");
    std::cout << "Game blocks: " << gameBlocks.size() << std::endl;
}

// Get all registry types
auto allTypes = registerSubsystem->GetAllRegistryTypes();
for (const auto& type : allTypes) {
    auto* registry = registerSubsystem->GetRegistry(type);
    std::cout << "Registry " << type << " has " << registry->GetRegistrationCount() << " items" << std::endl;
}
```

### Bulk Operations

```cpp
// Get total registrations across all registries
size_t totalItems = registerSubsystem->GetTotalRegistrations();

// Clear all registries
registerSubsystem->ClearAllRegistries();

// Get all keys from a specific registry
auto* blockRegistry = registerSubsystem->GetRegistry<GameBlock>();
auto allKeys = blockRegistry->GetAllKeys();
for (const auto& key : allKeys) {
    std::cout << "Registered: " << key.ToString() << std::endl;
}
```

## Configuration

### RegisterConfig Options

```cpp
struct RegisterConfig
{
    bool enableEvents = true;        // Enable event firing for registration changes
    bool threadSafe = true;          // Enable thread-safe operations
    bool allowDuplicateNames = false; // Allow duplicate names (not recommended)
    bool enableNamespaces = true;    // Enable namespace support
    
    // Default namespaces to initialize
    std::vector<NamespaceEntry> defaultNamespaces = {
        {"engine", true},
        {"game", true}
    };
};
```

## Advanced Features

### Custom Registry Creation

```cpp
// Create registry for custom type
auto* customRegistry = registerSubsystem->CreateRegistry<MyCustomClass>("MyCustomType");

// Registry is automatically managed by RegisterSubsystem
```

### Event Handling

When `enableEvents` is true, the RegisterSubsystem fires events:

```cpp
// Subscribe to registration events
SubscribeEventCallbackFunction("RegisterItem", [](EventArgs& args) {
    // Handle item registration
    return false; // Allow other handlers to process
});

SubscribeEventCallbackFunction("UnregisterItem", [](EventArgs& args) {
    // Handle item unregistration  
    return false;
});
```

### Thread Safety

When `threadSafe` is enabled, all registry operations are protected with shared mutexes:

```cpp
// Safe to call from multiple threads
std::thread t1([&]() {
    registerSubsystem->RegisterItem<GameBlock>("thread1_block", block1);
});

std::thread t2([&]() {
    auto block = registerSubsystem->GetItem<GameBlock>("some_block");
});
```

## Best Practices

### 1. Use Namespaces Consistently

```cpp
// Good: Consistent namespacing
registerSubsystem->RegisterItem<GameBlock>("mygame", "stone", stone);
registerSubsystem->RegisterItem<GameBlock>("mygame", "dirt", dirt);

// Avoid: Mixed naming patterns
registerSubsystem->RegisterItem<GameBlock>("stone", stone);      // No namespace
registerSubsystem->RegisterItem<GameBlock>("mygame", "dirt", dirt); // With namespace
```

### 2. Initialize Early

Register the RegisterSubsystem early in your application startup, before other systems that might depend on registered content.

### 3. Batch Registrations

```cpp
// Register related items together for better organization
void RegisterBlocks(RegisterSubsystem* registerSys) {
    registerSys->RegisterItem<GameBlock>("game", "stone", CreateStone());
    registerSys->RegisterItem<GameBlock>("game", "dirt", CreateDirt());
    registerSys->RegisterItem<GameBlock>("game", "glass", CreateGlass());
}

void RegisterItems(RegisterSubsystem* registerSys) {
    registerSys->RegisterItem<GameItem>("game", "sword", CreateSword());
    registerSys->RegisterItem<GameItem>("game", "shield", CreateShield());
}
```

### 4. Error Handling

```cpp
auto item = registerSubsystem->GetItem<GameBlock>("unknown_block");
if (!item) {
    LogError("Game", "Failed to find block: unknown_block");
    // Handle missing item gracefully
}
```

## Integration with Other Subsystems

### Resource System Integration

```cpp
// Load block definitions from resources and register them
auto* resourceSys = GEngine->GetSubsystem<ResourceSubsystem>();
auto* registerSys = GEngine->GetSubsystem<RegisterSubsystem>();

if (resourceSys && registerSys) {
    // Load block configuration from YAML/JSON
    auto blockConfig = resourceSys->GetResource(ResourceLocation("game", "blocks.yml"));
    
    // Parse and register blocks
    ParseAndRegisterBlocks(blockConfig, registerSys);
}
```

### Logger Integration

The RegisterSubsystem automatically integrates with the Logger subsystem for debugging and monitoring:

```cpp
// Logs are automatically generated for:
// - Subsystem initialization
// - Registration events (when enabled)
// - Namespace initialization
// - Error conditions
```

## Performance Considerations

1. **Thread Safety Overhead**: Disable thread safety if not needed for better performance
2. **Event System**: Disable events if not using them to reduce overhead  
3. **Registry Size**: Large registries are efficiently handled with hash maps
4. **Memory Management**: Uses `std::shared_ptr` for automatic memory management

## Error Handling

Common error scenarios and how they're handled:

- **Invalid Registration Key**: Returns `nullptr` on retrieval
- **Duplicate Registration**: Overwrites existing registration (default behavior)
- **Missing Registry**: Creates registry automatically on first registration
- **Thread Contention**: Handled by shared mutexes when thread safety is enabled

## Example: Complete Game Integration

```cpp
// App.cpp - Initialize RegisterSubsystem
void App::Startup() {
    // ... other subsystems ...
    
    RegisterConfig config;
    config.enableEvents = true;
    config.threadSafe = true;
    auto registerSubsystem = std::make_unique<RegisterSubsystem>(config);
    GEngine->RegisterSubsystem(std::move(registerSubsystem));
    
    // Register game content
    RegisterGameContent();
}

void App::RegisterGameContent() {
    auto* registerSys = GEngine->GetSubsystem<RegisterSubsystem>();
    
    // Register blocks
    RegisterBlocks(registerSys);
    RegisterItems(registerSys);
    RegisterEntities(registerSys);
    RegisterRecipes(registerSys);
    
    LogInfo("Game", "Registered %zu total items", registerSys->GetTotalRegistrations());
}
```

## Conclusion

The RegisterSubsystem provides a robust, type-safe, and efficient way to manage game content registration. By following Minecraft Neoforge's proven patterns while adapting them for C++, it offers both familiarity for modders and performance for game engines.

The system's flexibility allows it to handle any type of registrable content, from simple blocks and items to complex recipes and world generation features, making it a cornerstone of the Eurekiel engine's content management architecture.
# Eurekiel Engine ResourceSubsystem User Guide

## Table of Contents

1. [Overview & Introduction](#overview--introduction)
2. [Core Concepts](#core-concepts)
3. [Architecture Overview](#architecture-overview)
4. [Configuration Guide](#configuration-guide)
5. [API Reference](#api-reference)
6. [Usage Examples](#usage-examples)
7. [File Organization Best Practices](#file-organization-best-practices)
8. [Advanced Features](#advanced-features)
9. [Troubleshooting & FAQ](#troubleshooting--faq)

---

## Overview & Introduction

The Eurekiel ResourceSubsystem is a sophisticated resource management system inspired by Minecraft Neoforge and SpigotAPI. It provides a namespace-based approach to organizing, loading, and managing game assets with automatic scanning, caching, and async loading capabilities.

### Key Features

- **Namespace-based Organization**: Resources are identified using `namespace:path` format (e.g., `engine:textures/gui/background`)
- **Automatic Resource Scanning**: Discovers and indexes resources from configured directories
- **Intelligent Caching**: LRU cache system with configurable size limits and eviction policies
- **Async Loading**: Non-blocking resource loading with thread pool management
- **Hot Reload Support**: Automatic detection and reloading of modified resources during development
- **Extensible Architecture**: Plugin system for custom resource providers and loaders
- **Thread-Safe**: Multi-threaded access with proper synchronization
- **Performance Monitoring**: Built-in statistics and performance limiting

### Quick Start Example

```cpp
#include "Engine/Resource/ResourceSubsystem.hpp"

using namespace enigma::resource;

// Configure the resource system
ResourceConfig config;
config.baseAssetPath = ".enigma/assets";
config.enableHotReload = true;
config.logResourceLoads = true;

// Create and initialize the subsystem
ResourceSubsystem resourceSystem(config);
resourceSystem.Startup();

// Load a texture resource
auto texture = resourceSystem.GetResource(ResourceLocation("engine", "textures/gui/button"));
if (texture && texture->IsLoaded()) {
    // Use the loaded texture
    const void* data = texture->GetRawData();
    size_t size = texture->GetRawDataSize();
}
```

---

## Core Concepts

### ResourceLocation

The `ResourceLocation` class is the core identifier system for resources, using the format `namespace:path`. This design is directly inspired by Minecraft's resource location system.

#### Format: `namespace:path`
- **Namespace**: Categorizes resources by source or purpose (e.g., `engine`, `game`, `mod`)
- **Path**: Hierarchical path to the resource within the namespace (e.g., `textures/gui/background`)

#### Examples:
- `engine:textures/gui/button` → Engine UI button texture
- `game:models/characters/player` → Game player character model
- `default:audio/music/theme` → Default theme music

#### Validation Rules:
- **Namespace**: Must contain only lowercase letters, numbers, underscores, and dots
- **Path**: Must contain only lowercase letters, numbers, underscores, dots, hyphens, and forward slashes
- Both namespace and path cannot be empty

```cpp
// Valid ResourceLocation examples
ResourceLocation loc1("engine", "textures/gui/button");
ResourceLocation loc2("game:models/characters/player");
ResourceLocation loc3 = ResourceLocation::Parse("default:audio/music/theme").value();

// Utility methods
std::string fullPath = loc1.ToString(); // "engine:textures/gui/button"
ResourceLocation prefixed = loc1.WithPrefix("hd/"); // "engine:hd/textures/gui/button"
ResourceLocation newPath = loc1.WithPath("textures/gui/menu"); // "engine:textures/gui/menu"
```

### Namespaces

Namespaces provide a way to organize resources by their source, purpose, or mod. The system supports multiple namespaces with individual configuration:

- **engine**: Core engine resources (UI, system textures, default shaders)
- **game**: Game-specific resources (levels, characters, gameplay assets)
- **default**: Default/fallback resources
- **mod_name**: Mod-specific resources (user modifications, expansions)

### Resource Types

The system automatically detects resource types based on file extensions:

| Type | Extensions | Description |
|------|------------|-------------|
| TEXTURE | .png, .jpg, .jpeg, .bmp, .tga, .dds | Image files for rendering |
| MODEL | .obj, .fbx, .gltf, .glb, .dae, .json | 3D model files |
| SHADER | .vert, .frag, .glsl, .hlsl, .shader | Shader source files |
| AUDIO | .wav, .mp3, .ogg, .flac, .m4a | Audio files |
| FONT | .ttf, .otf, .fnt | Font files |
| TEXT | .txt, .cfg, .ini, .xml, .yaml, .yml | Text configuration files |
| BINARY | .bin, .dat | Binary data files |
| UNKNOWN | All others | Generic binary resources |

### Directory Structure

Resources are organized in a hierarchical directory structure under the base asset path:

```
.enigma/assets/
├── engine/
│   ├── textures/
│   │   ├── gui/
│   │   │   ├── button.png
│   │   │   └── background.jpg
│   │   └── test/
│   │       └── TestUV.png
│   └── shaders/
│       ├── Default.hlsl
│       └── Diffuse.hlsl
├── default/
│   └── textures/
│       └── gui/
│           └── fallback.png
└── game/
    ├── models/
    │   └── player.obj
    └── audio/
        └── theme.ogg
```

---

## Architecture Overview

### Component Diagram

```
┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│   ResourceSubsystem │◄──►│  ResourceProvider   │◄──►│  ResourceLoader     │
│                     │    │                     │    │                     │
│ • Resource Discovery│    │ • File System       │    │ • Raw Data Parser   │
│ • Caching           │    │ • Archive Support   │    │ • Format Specific   │
│ • Async Loading     │    │ • Network Sources   │    │ • Extensible        │
│ • Hot Reload        │    │ • Custom Sources    │    │ • Priority Based    │
└─────────────────────┘    └─────────────────────┘    └─────────────────────┘
           │                           │                           │
           │                           │                           │
           ▼                           ▼                           ▼
┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│  ResourceMetadata   │    │  ResourceLocation   │    │    IResource        │
│                     │    │                     │    │                     │
│ • File Information  │    │ • Namespace:Path    │    │ • Loaded Data       │
│ • Type Detection    │    │ • Validation        │    │ • Metadata Access   │
│ • Dependencies      │    │ • Utility Methods   │    │ • Type Information  │
└─────────────────────┘    └─────────────────────┘    └─────────────────────┘
```

### Core Components

#### 1. ResourceSubsystem
The main manager class responsible for:
- **Resource Discovery**: Scanning directories and building resource index
- **Loading Management**: Synchronous and asynchronous resource loading
- **Caching**: LRU cache with size limits and automatic eviction
- **Hot Reload**: Monitoring file changes and reloading modified resources
- **Performance Control**: Limiting resource loading per frame to maintain performance

#### 2. ResourceProvider
Abstract interface for resource sources with `FileSystemResourceProvider` as default implementation:
- **Resource Discovery**: Scanning and listing available resources
- **Data Reading**: Loading raw binary data from sources
- **Metadata Extraction**: Providing file information and resource details
- **Extensible**: Support for archives, network sources, or custom providers

#### 3. ResourceLoader
Abstract interface for parsing raw data into resource objects:
- **Format Support**: Each loader handles specific file formats
- **Priority System**: Higher priority loaders are preferred for overlapping formats
- **Extensible**: Easy to add support for new resource formats
- **Fallback**: RawResourceLoader provides generic binary data access

#### 4. ResourceMetadata
Container for resource information:
- **Location**: ResourceLocation identifier
- **File Info**: Path, size, modification time
- **Type**: Automatically detected resource type
- **State**: Loading status (NOT_LOADED, LOADING, LOADED, ERROR)
- **Dependencies**: Future support for resource dependencies

---

## Configuration Guide

### ResourceConfig Structure

The `ResourceConfig` class provides comprehensive configuration options for the resource system:

```cpp
ResourceConfig config;

// Basic Configuration
config.baseAssetPath = ".enigma/assets";        // Base directory for resources
config.maxCacheSize = 512 * 1024 * 1024;       // 512MB cache limit
config.maxCachedResources = 1000;              // Maximum cached resource count
config.loadThreadCount = 2;                    // Worker threads for async loading

// Hot Reload Configuration
config.enableHotReload = false;                // Enable file change monitoring
config.hotReloadCheckInterval = 1.0f;          // Check interval in seconds

// Memory Management
config.useMemoryMapping = false;               // Enable memory-mapped files
config.minFileSizeForMemoryMap = 1024 * 1024;  // 1MB minimum for memory mapping

// Async Loading Configuration
config.enableParallelLoading = true;           // Enable async loading
config.minFileSizeForAsync = 100 * 1024;       // 100KB minimum for async loading
config.asyncLoadQueueSize = 100;               // Maximum queued async requests

// Cache Configuration
config.enableLRUCache = true;                  // Enable LRU eviction
config.compressCache = false;                  // Enable cache compression
config.cacheEvictionThreshold = 0.9f;          // Start eviction at 90% full

// Debug Configuration
config.logResourceLoads = false;               // Log resource loading
config.logCacheMisses = false;                 // Log cache misses
config.logCacheEvictions = false;              // Log cache evictions
config.validateResourcePaths = true;           // Validate resource paths
config.printScanResults = false;               // Print scan results
config.traceResourceDependencies = false;      // Trace dependencies
```

### Namespace Configuration

Add and configure namespaces for different resource sources:

```cpp
// Add a new namespace
config.AddNamespace("mods", "path/to/mods");
config.AddNamespace("user", "user/custom/resources");

// Configure namespace preloading
config.EnableNamespacePreload("engine", {"textures/gui/*", "shaders/*"});
config.EnableNamespacePreload("game", {}); // Empty = preload all

// Manual namespace configuration
ResourceConfig::NamespaceEntry customNamespace;
customNamespace.name = "dlc";
customNamespace.customPath = "dlc/assets";
customNamespace.autoScan = true;
customNamespace.preloadAll = false;
customNamespace.preloadPatterns = {"textures/ui/*"};
config.namespaces.push_back(customNamespace);
```

### Performance Tuning

Configure performance limits to maintain smooth frame rates:

```cpp
// Performance Limits
config.performanceLimits.maxLoadAttemptsPerFrame = 5;    // Max resources per frame
config.performanceLimits.maxBytesPerFrame = 10 * 1024 * 1024; // 10MB per frame
config.performanceLimits.maxLoadTimePerFrame = 0.005;    // 5ms per frame
```

### Extension Mapping

Customize file extension to resource type mappings:

```cpp
// Add custom extension mappings
ResourceConfig::ExtensionMapping customMapping;
customMapping.extension = ".myformat";
customMapping.type = ResourceType::BINARY;
config.extensionMappings.push_back(customMapping);

// Get type for extension
ResourceType type = config.GetTypeForExtension(".png"); // Returns TEXTURE
```

---

## API Reference

### ResourceSubsystem Class

#### Lifecycle Management

```cpp
class ResourceSubsystem {
public:
    explicit ResourceSubsystem(ResourceConfig& config);
    ~ResourceSubsystem();
    
    void Startup();     // Initialize the resource system
    void Shutdown();    // Clean up all resources and threads
    void Update();      // Update per frame (hot reload, async loading, etc.)
};
```

#### Resource Access

```cpp
// Check if resource exists
bool HasResource(const ResourceLocation& location) const;

// Synchronous resource loading
ResourcePtr GetResource(const ResourceLocation& location);

// Asynchronous resource loading
std::future<ResourcePtr> GetResourceAsync(const ResourceLocation& location);

// Preload multiple resources
void PreloadResources(
    const std::vector<ResourceLocation>& locations,
    std::function<void(size_t loaded, size_t total)> callback = nullptr
);
```

#### Resource Queries

```cpp
// Get resource metadata
std::optional<ResourceMetadata> GetMetadata(const ResourceLocation& location) const;

// List resources by namespace and/or type
std::vector<ResourceLocation> ListResources(
    const std::string& namespaceName = "",
    ResourceType type = ResourceType::UNKNOWN
) const;

// Search resources with pattern matching
std::vector<ResourceLocation> SearchResources(
    const std::string& pattern,
    ResourceType type = ResourceType::UNKNOWN
) const;
```

#### Cache Management

```cpp
// Clear entire cache
void ClearCache();

// Unload specific resource
void UnloadResource(const ResourceLocation& location);

// Get cache statistics
struct CacheStats {
    size_t totalSize;      // Total cache size in bytes
    size_t resourceCount;  // Number of cached resources
    size_t hitCount;       // Cache hits
    size_t missCount;      // Cache misses
    float hitRate;         // Hit rate percentage
    size_t evictionCount;  // Number of evictions
};

CacheStats GetCacheStats() const;
void ResetCacheStats();
```

#### Resource Scanning

```cpp
// Scan all configured namespaces
void ScanResources(std::function<void(const std::string& current, size_t scanned)> callback = nullptr);

// Scan specific namespace
void ScanNamespace(const std::string& namespaceName);
```

#### Hot Reload

```cpp
// Check for modified resources and reload them
size_t CheckAndReloadModifiedResources();
```

#### Performance Monitoring

```cpp
struct PerformanceStats {
    size_t loadAttemptsThisFrame;  // Loading attempts this frame
    size_t bytesLoadedThisFrame;   // Bytes loaded this frame
    double loadTimeThisFrame;      // Time spent loading this frame
    bool isLoadLimited;            // Whether loading is currently limited
    size_t asyncQueueSize;         // Size of async loading queue
    size_t activeLoadThreads;      // Number of active worker threads
};

PerformanceStats GetPerformanceStats() const;
```

#### Provider and Loader Management

```cpp
// Add/remove resource providers
void AddResourceProvider(std::shared_ptr<IResourceProvider> provider);
void RemoveResourceProvider(const std::string& name);
std::vector<std::shared_ptr<IResourceProvider>> GetResourceProviders() const;

// Access loader registry
LoaderRegistry& GetLoaderRegistry();
void RegisterLoader(std::shared_ptr<IResourceLoader> loader);
```

### ResourceLocation Class

```cpp
class ResourceLocation {
public:
    // Constructors
    ResourceLocation(std::string_view namespace_id, std::string_view path);
    ResourceLocation(std::string_view fullLocation); // "namespace:path" format
    
    // Static factory methods
    static std::optional<ResourceLocation> Parse(std::string_view location);
    static ResourceLocation WithDefaultNamespace(std::string_view path);
    
    // Getters
    const std::string& GetNamespace() const;
    const std::string& GetPath() const;
    
    // Utility methods
    std::string ToString() const;
    ResourceLocation WithPrefix(std::string_view prefix) const;
    ResourceLocation WithSuffix(std::string_view suffix) const;
    ResourceLocation WithPath(std::string_view newPath) const;
    
    // Validation
    static bool IsValidNamespace(std::string_view namespace_id);
    static bool IsValidPath(std::string_view path);
    
    // Comparison operators
    bool operator==(const ResourceLocation& other) const;
    bool operator!=(const ResourceLocation& other) const;
    bool operator<(const ResourceLocation& other) const;
};
```

### IResourceProvider Interface

```cpp
class IResourceProvider {
public:
    virtual ~IResourceProvider() = default;
    
    virtual std::string GetName() const = 0;
    virtual bool HasResource(const ResourceLocation& location) const = 0;
    virtual std::optional<ResourceMetadata> GetMetadata(const ResourceLocation& location) const = 0;
    virtual std::vector<uint8_t> ReadResource(const ResourceLocation& location) = 0;
    virtual std::vector<ResourceLocation> ListResources(
        const std::string& namespace_id = "",
        ResourceType type = ResourceType::UNKNOWN
    ) const = 0;
    
    virtual int GetPriority() const { return 0; }
};
```

### IResourceLoader Interface

```cpp
class IResourceLoader {
public:
    virtual ~IResourceLoader() = default;
    
    virtual ResourcePtr Load(const ResourceMetadata& metadata, const std::vector<uint8_t>& data) = 0;
    virtual std::set<std::string> GetSupportedExtensions() const = 0;
    virtual std::string GetLoaderName() const = 0;
    virtual int GetPriority() const { return 0; }
    virtual bool CanLoad(const ResourceMetadata& metadata) const;
};
```

### IResource Interface

```cpp
class IResource {
public:
    virtual ~IResource() = default;
    
    virtual const ResourceMetadata& GetMetadata() const = 0;
    virtual ResourceType GetType() const = 0;
    virtual bool IsLoaded() const = 0;
    virtual const void* GetRawData() const { return nullptr; }
    virtual size_t GetRawDataSize() const { return 0; }
};
```

---

## Usage Examples

### Basic Resource Loading

```cpp
#include "Engine/Resource/ResourceSubsystem.hpp"

using namespace enigma::resource;

void InitializeResourceSystem() {
    // Configure the resource system
    ResourceConfig config;
    config.baseAssetPath = ".enigma/assets";
    config.enableHotReload = true;
    config.logResourceLoads = true;
    
    // Create and start the subsystem
    ResourceSubsystem resourceSystem(config);
    resourceSystem.Startup();
    
    // Load a texture synchronously
    ResourceLocation textureLocation("engine", "textures/gui/button");
    auto texture = resourceSystem.GetResource(textureLocation);
    
    if (texture && texture->IsLoaded()) {
        std::cout << "Loaded texture: " << texture->GetRawDataSize() << " bytes" << std::endl;
        
        // Access raw data
        const void* data = texture->GetRawData();
        size_t size = texture->GetRawDataSize();
        
        // Use the texture data...
    }
}
```

### Async Resource Loading

```cpp
void LoadResourcesAsync(ResourceSubsystem& resourceSystem) {
    std::vector<ResourceLocation> resourcesToLoad = {
        ResourceLocation("game", "models/character/player"),
        ResourceLocation("game", "textures/character/player_diffuse"),
        ResourceLocation("game", "textures/character/player_normal"),
        ResourceLocation("engine", "shaders/character")
    };
    
    std::vector<std::future<ResourcePtr>> futures;
    
    // Start async loading
    for (const auto& location : resourcesToLoad) {
        futures.push_back(resourceSystem.GetResourceAsync(location));
    }
    
    // Process loaded resources
    for (size_t i = 0; i < futures.size(); ++i) {
        auto resource = futures[i].get(); // Wait for completion
        
        if (resource && resource->IsLoaded()) {
            std::cout << "Loaded: " << resourcesToLoad[i].ToString() 
                      << " (" << resource->GetRawDataSize() << " bytes)" << std::endl;
        } else {
            std::cerr << "Failed to load: " << resourcesToLoad[i].ToString() << std::endl;
        }
    }
}
```

### Resource Preloading with Progress Callback

```cpp
void PreloadGameAssets(ResourceSubsystem& resourceSystem) {
    // Get all game UI textures
    auto uiTextures = resourceSystem.ListResources("game", ResourceType::TEXTURE);
    
    // Filter UI textures only
    std::vector<ResourceLocation> uiResources;
    for (const auto& location : uiTextures) {
        if (location.GetPath().find("ui/") == 0) {
            uiResources.push_back(location);
        }
    }
    
    // Preload with progress callback
    resourceSystem.PreloadResources(uiResources, 
        [](size_t loaded, size_t total) {
            float progress = (float)loaded / (float)total * 100.0f;
            std::cout << "Loading progress: " << progress << "% (" 
                      << loaded << "/" << total << ")" << std::endl;
        }
    );
}
```

### Resource Search and Pattern Matching

```cpp
void SearchResources(ResourceSubsystem& resourceSystem) {
    // Search for all GUI textures
    auto guiTextures = resourceSystem.SearchResources("*gui*", ResourceType::TEXTURE);
    
    std::cout << "Found " << guiTextures.size() << " GUI textures:" << std::endl;
    for (const auto& location : guiTextures) {
        std::cout << "  " << location.ToString() << std::endl;
    }
    
    // Search for all shader files
    auto shaders = resourceSystem.SearchResources("*.hlsl", ResourceType::SHADER);
    
    std::cout << "Found " << shaders.size() << " HLSL shaders:" << std::endl;
    for (const auto& location : shaders) {
        auto metadata = resourceSystem.GetMetadata(location);
        if (metadata) {
            std::cout << "  " << location.ToString() 
                      << " (" << metadata->fileSize << " bytes)" << std::endl;
        }
    }
}
```

### Custom Namespace Configuration

```cpp
ResourceConfig CreateCustomConfig() {
    ResourceConfig config;
    config.baseAssetPath = ".enigma/assets";
    
    // Add game-specific namespace
    config.AddNamespace("game", "game/assets");
    
    // Add mod support
    config.AddNamespace("mod_graphics", "mods/graphics_overhaul/assets");
    config.AddNamespace("mod_audio", "mods/audio_pack/assets");
    
    // Configure preloading for critical resources
    config.EnableNamespacePreload("engine", {
        "textures/gui/*",
        "shaders/core/*",
        "fonts/*"
    });
    
    // Preload all game UI resources
    config.EnableNamespacePreload("game", {"textures/ui/*"});
    
    return config;
}
```

### Cache Management and Statistics

```cpp
void ManageCache(ResourceSubsystem& resourceSystem) {
    // Get cache statistics
    auto stats = resourceSystem.GetCacheStats();
    
    std::cout << "Cache Statistics:" << std::endl;
    std::cout << "  Resources: " << stats.resourceCount << std::endl;
    std::cout << "  Total Size: " << stats.totalSize / 1024 / 1024 << " MB" << std::endl;
    std::cout << "  Hit Rate: " << stats.hitRate << "%" << std::endl;
    std::cout << "  Evictions: " << stats.evictionCount << std::endl;
    
    // Check if cache is getting full
    ResourceConfig& config = resourceSystem.GetConfig();
    float usage = (float)stats.totalSize / (float)config.maxCacheSize;
    
    if (usage > 0.8f) {
        std::cout << "Cache usage high: " << (usage * 100.0f) << "%" << std::endl;
        
        // Optionally clear cache or unload specific resources
        resourceSystem.UnloadResource(ResourceLocation("game", "models/large_model"));
    }
}
```

### Hot Reload Development Workflow

```cpp
void SetupHotReload(ResourceSubsystem& resourceSystem) {
    ResourceConfig& config = resourceSystem.GetConfig();
    config.enableHotReload = true;
    config.hotReloadCheckInterval = 0.5f; // Check every 500ms
    config.logResourceLoads = true;
    
    // In your main loop or update function
    auto reloadedCount = resourceSystem.CheckAndReloadModifiedResources();
    if (reloadedCount > 0) {
        std::cout << "Reloaded " << reloadedCount << " modified resources" << std::endl;
    }
}
```

### Custom Resource Provider Implementation

```cpp
class ArchiveResourceProvider : public IResourceProvider {
private:
    std::string m_archivePath;
    std::string m_name;
    
public:
    ArchiveResourceProvider(const std::string& archivePath, const std::string& name)
        : m_archivePath(archivePath), m_name(name) {}
    
    std::string GetName() const override {
        return m_name;
    }
    
    bool HasResource(const ResourceLocation& location) const override {
        // Check if resource exists in archive
        return CheckArchiveContainsResource(location);
    }
    
    std::optional<ResourceMetadata> GetMetadata(const ResourceLocation& location) const override {
        // Extract metadata from archive
        if (HasResource(location)) {
            ResourceMetadata metadata(location, m_archivePath);
            // Set additional metadata from archive...
            return metadata;
        }
        return std::nullopt;
    }
    
    std::vector<uint8_t> ReadResource(const ResourceLocation& location) override {
        // Extract and return resource data from archive
        return ExtractResourceFromArchive(location);
    }
    
    std::vector<ResourceLocation> ListResources(
        const std::string& namespace_id = "",
        ResourceType type = ResourceType::UNKNOWN
    ) const override {
        // List all resources in archive
        return GetArchiveResourceList(namespace_id, type);
    }
    
    int GetPriority() const override {
        return 10; // Higher priority than file system
    }
    
private:
    bool CheckArchiveContainsResource(const ResourceLocation& location) const {
        // Implementation specific to archive format
        return false;
    }
    
    std::vector<uint8_t> ExtractResourceFromArchive(const ResourceLocation& location) {
        // Implementation specific to archive format
        return {};
    }
    
    std::vector<ResourceLocation> GetArchiveResourceList(
        const std::string& namespace_id, ResourceType type) const {
        // Implementation specific to archive format
        return {};
    }
};

// Register the custom provider
void RegisterCustomProvider(ResourceSubsystem& resourceSystem) {
    auto archiveProvider = std::make_shared<ArchiveResourceProvider>(
        "assets.pak", "ArchiveProvider"
    );
    resourceSystem.AddResourceProvider(archiveProvider);
}
```

### Custom Resource Loader Implementation

```cpp
class TextureResourceLoader : public IResourceLoader {
public:
    ResourcePtr Load(const ResourceMetadata& metadata, const std::vector<uint8_t>& data) override {
        // Parse texture data and create texture resource
        auto textureResource = std::make_shared<TextureResource>(metadata);
        
        // Load texture data using your graphics API
        if (LoadTextureData(textureResource, data)) {
            return textureResource;
        }
        
        return nullptr;
    }
    
    std::set<std::string> GetSupportedExtensions() const override {
        return {".png", ".jpg", ".jpeg", ".bmp", ".tga", ".dds"};
    }
    
    std::string GetLoaderName() const override {
        return "TextureResourceLoader";
    }
    
    int GetPriority() const override {
        return 100; // High priority for texture files
    }
    
private:
    bool LoadTextureData(std::shared_ptr<TextureResource> resource, 
                        const std::vector<uint8_t>& data) {
        // Implementation specific to your graphics API
        return true;
    }
};

// Register the custom loader
void RegisterCustomLoader(ResourceSubsystem& resourceSystem) {
    resourceSystem.RegisterLoader(std::make_shared<TextureResourceLoader>());
}
```

---

## File Organization Best Practices

### Recommended Directory Structure

Organize your resources using a clear hierarchical structure that reflects their purpose and usage:

```
.enigma/assets/
├── engine/                    # Core engine resources
│   ├── textures/
│   │   ├── gui/              # User interface textures
│   │   │   ├── buttons/
│   │   │   ├── icons/
│   │   │   └── backgrounds/
│   │   ├── debug/            # Debug and development textures
│   │   └── effects/          # Particle and effect textures
│   ├── shaders/              # Engine shaders
│   │   ├── core/            # Essential rendering shaders
│   │   ├── post/            # Post-processing effects
│   │   └── debug/           # Debug visualization shaders
│   ├── fonts/               # System fonts
│   └── audio/
│       └── system/          # System sounds (UI clicks, etc.)
├── game/                     # Game-specific resources
│   ├── textures/
│   │   ├── characters/      # Character textures
│   │   ├── environments/    # Environment textures
│   │   ├── items/          # Item and object textures
│   │   └── ui/             # Game UI elements
│   ├── models/
│   │   ├── characters/     # Character models
│   │   ├── props/          # Environmental props
│   │   └── weapons/        # Weapon models
│   ├── audio/
│   │   ├── music/          # Background music
│   │   ├── sfx/            # Sound effects
│   │   └── voice/          # Voice acting
│   └── levels/             # Level data and configurations
├── default/                  # Fallback resources
│   ├── textures/
│   │   ├── missing.png     # Missing texture placeholder
│   │   └── error.png       # Error texture
│   └── audio/
│       └── silence.wav     # Silent audio placeholder
└── mods/                    # Mod-specific resources (optional)
    ├── mod_name_1/
    └── mod_name_2/
```

### Namespace Naming Conventions

Follow consistent naming patterns for namespaces:

- **engine**: Core engine functionality and shared resources
- **game**: Main game content (use your game's name: `mygame`, `spaceshooter`)
- **default**: Fallback and placeholder resources
- **mod_[name]**: Individual mod namespaces (e.g., `mod_graphics_overhaul`)
- **dev**: Development and debug resources
- **test**: Resources for testing and development

### Resource Naming Patterns

Use descriptive, consistent naming patterns:

#### Textures
```
textures/[category]/[subcategory]/[name]_[variant]
├── textures/gui/buttons/menu_button_normal
├── textures/gui/buttons/menu_button_hover
├── textures/gui/buttons/menu_button_pressed
├── textures/characters/player/player_diffuse
├── textures/characters/player/player_normal
└── textures/environments/forest/tree_bark_01
```

#### Models
```
models/[category]/[name]/[lod]
├── models/characters/player/player_lod0
├── models/characters/player/player_lod1
├── models/props/crate/wooden_crate
└── models/weapons/rifle/assault_rifle
```

#### Audio
```
audio/[category]/[subcategory]/[name]
├── audio/music/menu/main_theme
├── audio/sfx/weapons/rifle_shot
├── audio/sfx/ui/button_click
└── audio/voice/narrator/intro_01
```

#### Shaders
```
shaders/[pipeline]/[purpose]
├── shaders/forward/standard
├── shaders/forward/transparent
├── shaders/deferred/gbuffer
└── shaders/post/bloom
```

### File Format Recommendations

Choose appropriate file formats for different resource types:

#### Textures
- **PNG**: UI elements, sprites with transparency
- **JPG**: Photographs, diffuse textures without transparency
- **DDS**: Compressed textures for runtime use
- **TGA**: High-quality textures for processing

#### Models
- **OBJ**: Simple static models, good for prototyping
- **FBX**: Complex models with animations and materials
- **GLTF/GLB**: Standard format with good tooling support
- **JSON**: Custom model format or model metadata

#### Audio
- **WAV**: High-quality, uncompressed audio
- **OGG**: Compressed audio with good quality/size ratio
- **MP3**: Widely supported compressed audio

#### Shaders
- **HLSL**: DirectX shaders
- **GLSL**: OpenGL shaders
- **Custom**: Engine-specific shader formats

### Version Control Considerations

When using version control with resources:

1. **Large Files**: Use Git LFS for binary resources
2. **Compression**: Store uncompressed source assets, compress for runtime
3. **Metadata**: Keep resource metadata in text format when possible
4. **Incremental**: Structure assets to enable incremental updates

### Localization Support

Organize resources for multi-language support:

```
.enigma/assets/
├── engine/
│   └── fonts/
│       ├── latin/          # Latin character fonts
│       ├── cyrillic/       # Cyrillic character fonts
│       └── cjk/           # Chinese/Japanese/Korean fonts
└── game/
    ├── text/
    │   ├── en/            # English text resources
    │   ├── es/            # Spanish text resources
    │   └── zh/            # Chinese text resources
    └── audio/
        └── voice/
            ├── en/        # English voice acting
            ├── es/        # Spanish voice acting
            └── zh/        # Chinese voice acting
```

---

## Advanced Features

### Performance Monitoring and Optimization

The ResourceSubsystem provides comprehensive performance monitoring to help optimize resource loading:

```cpp
void MonitorPerformance(ResourceSubsystem& resourceSystem) {
    auto perfStats = resourceSystem.GetPerformanceStats();
    auto cacheStats = resourceSystem.GetCacheStats();
    
    // Monitor frame-by-frame loading
    if (perfStats.isLoadLimited) {
        std::cout << "Warning: Resource loading limited this frame" << std::endl;
        std::cout << "  Attempts: " << perfStats.loadAttemptsThisFrame << std::endl;
        std::cout << "  Bytes: " << perfStats.bytesLoadedThisFrame / 1024 << " KB" << std::endl;
        std::cout << "  Time: " << perfStats.loadTimeThisFrame * 1000.0 << " ms" << std::endl;
    }
    
    // Monitor cache performance
    if (cacheStats.hitRate < 80.0f) {
        std::cout << "Low cache hit rate: " << cacheStats.hitRate << "%" << std::endl;
        // Consider preloading more resources or increasing cache size
    }
    
    // Monitor async loading queue
    if (perfStats.asyncQueueSize > 50) {
        std::cout << "Large async queue: " << perfStats.asyncQueueSize << " items" << std::endl;
        // Consider adding more worker threads
    }
}
```

### Memory Mapping Configuration

For large files, memory mapping can improve performance:

```cpp
ResourceConfig ConfigureMemoryMapping() {
    ResourceConfig config;
    
    // Enable memory mapping for large files
    config.useMemoryMapping = true;
    config.minFileSizeForMemoryMap = 1024 * 1024; // 1MB minimum
    
    // Memory mapping is especially useful for:
    // - Large texture atlases
    // - Audio files
    // - Level data files
    // - Model files
    
    return config;
}
```

### Advanced Caching Strategies

Configure caching for different usage patterns:

```cpp
ResourceConfig ConfigureAdvancedCaching() {
    ResourceConfig config;
    
    // Large cache for texture-heavy applications
    config.maxCacheSize = 2048 * 1024 * 1024; // 2GB
    config.maxCachedResources = 5000;
    
    // Aggressive eviction for memory-constrained environments
    config.cacheEvictionThreshold = 0.7f; // Start evicting at 70%
    
    // Enable compression for text-based resources
    config.compressCache = true;
    
    return config;
}
```

### Custom Resource Dependencies

Implement resource dependency tracking:

```cpp
class DependencyAwareLoader : public IResourceLoader {
public:
    ResourcePtr Load(const ResourceMetadata& metadata, const std::vector<uint8_t>& data) override {
        auto resource = CreateResource(metadata, data);
        
        // Extract dependencies from resource
        auto dependencies = ExtractDependencies(data);
        
        // Update metadata with dependencies
        const_cast<ResourceMetadata&>(metadata).dependencies = dependencies;
        
        return resource;
    }
    
private:
    std::vector<ResourceLocation> ExtractDependencies(const std::vector<uint8_t>& data) {
        // Parse resource data to find references to other resources
        std::vector<ResourceLocation> deps;
        
        // Example: Parse material file to find texture references
        // deps.push_back(ResourceLocation("game", "textures/material/diffuse"));
        // deps.push_back(ResourceLocation("game", "textures/material/normal"));
        
        return deps;
    }
    
    ResourcePtr CreateResource(const ResourceMetadata& metadata, const std::vector<uint8_t>& data) {
        // Create appropriate resource type
        return std::make_shared<RawResource>(metadata, std::vector<uint8_t>(data));
    }
};
```

### Streaming Resource System

Implement streaming for large worlds:

```cpp
class StreamingResourceManager {
private:
    ResourceSubsystem& m_resourceSystem;
    std::unordered_set<ResourceLocation> m_activeRegions;
    
public:
    StreamingResourceManager(ResourceSubsystem& resourceSystem) 
        : m_resourceSystem(resourceSystem) {}
    
    void UpdateStreamingRegion(const Vec3& position, float radius) {
        auto newRegions = CalculateVisibleRegions(position, radius);
        
        // Unload regions that are no longer visible
        for (const auto& region : m_activeRegions) {
            if (newRegions.find(region) == newRegions.end()) {
                UnloadRegion(region);
            }
        }
        
        // Load new regions
        for (const auto& region : newRegions) {
            if (m_activeRegions.find(region) == m_activeRegions.end()) {
                LoadRegion(region);
            }
        }
        
        m_activeRegions = newRegions;
    }
    
private:
    std::unordered_set<ResourceLocation> CalculateVisibleRegions(const Vec3& position, float radius) {
        std::unordered_set<ResourceLocation> regions;
        
        // Calculate which regions are visible based on position and radius
        // This would be specific to your world partitioning scheme
        
        return regions;
    }
    
    void LoadRegion(const ResourceLocation& region) {
        // Get all resources for this region
        auto pattern = region.GetPath() + "/*";
        auto resources = m_resourceSystem.SearchResources(pattern);
        
        // Preload region resources
        m_resourceSystem.PreloadResources(resources);
    }
    
    void UnloadRegion(const ResourceLocation& region) {
        // Unload resources for this region
        auto pattern = region.GetPath() + "/*";
        auto resources = m_resourceSystem.SearchResources(pattern);
        
        for (const auto& resource : resources) {
            m_resourceSystem.UnloadResource(resource);
        }
    }
};
```

### Resource Validation and Integrity

Implement resource validation for production builds:

```cpp
class ResourceValidator {
public:
    struct ValidationResult {
        bool isValid = true;
        std::vector<std::string> errors;
        std::vector<std::string> warnings;
    };
    
    ValidationResult ValidateResources(ResourceSubsystem& resourceSystem) {
        ValidationResult result;
        
        // Get all resources
        auto allResources = resourceSystem.ListResources();
        
        for (const auto& location : allResources) {
            auto metadata = resourceSystem.GetMetadata(location);
            if (!metadata) {
                result.errors.push_back("Missing metadata for: " + location.ToString());
                result.isValid = false;
                continue;
            }
            
            // Validate file exists
            if (!std::filesystem::exists(metadata->filePath)) {
                result.errors.push_back("File not found: " + metadata->filePath.string());
                result.isValid = false;
                continue;
            }
            
            // Validate file size
            if (metadata->fileSize == 0) {
                result.warnings.push_back("Empty file: " + location.ToString());
            }
            
            // Type-specific validation
            ValidateByType(*metadata, result);
        }
        
        return result;
    }
    
private:
    void ValidateByType(const ResourceMetadata& metadata, ValidationResult& result) {
        switch (metadata.type) {
            case ResourceType::TEXTURE:
                ValidateTexture(metadata, result);
                break;
            case ResourceType::MODEL:
                ValidateModel(metadata, result);
                break;
            case ResourceType::AUDIO:
                ValidateAudio(metadata, result);
                break;
            // Add more type-specific validations...
        }
    }
    
    void ValidateTexture(const ResourceMetadata& metadata, ValidationResult& result) {
        // Check texture dimensions, format, etc.
        auto ext = metadata.GetFileExtension();
        if (ext != ".png" && ext != ".jpg" && ext != ".dds") {
            result.warnings.push_back("Unsupported texture format: " + metadata.filePath.string());
        }
    }
    
    void ValidateModel(const ResourceMetadata& metadata, ValidationResult& result) {
        // Check model format, vertex count, etc.
        UNUSED(metadata)
        UNUSED(result)
    }
    
    void ValidateAudio(const ResourceMetadata& metadata, ValidationResult& result) {
        // Check audio format, sample rate, etc.
        UNUSED(metadata)
        UNUSED(result)
    }
};
```

### Resource Encryption and Security

Implement resource encryption for sensitive content:

```cpp
class EncryptedResourceProvider : public IResourceProvider {
private:
    std::shared_ptr<IResourceProvider> m_baseProvider;
    std::string m_encryptionKey;
    
public:
    EncryptedResourceProvider(std::shared_ptr<IResourceProvider> baseProvider, 
                             const std::string& encryptionKey)
        : m_baseProvider(baseProvider), m_encryptionKey(encryptionKey) {}
    
    std::vector<uint8_t> ReadResource(const ResourceLocation& location) override {
        auto encryptedData = m_baseProvider->ReadResource(location);
        return DecryptData(encryptedData, m_encryptionKey);
    }
    
    // Delegate other methods to base provider
    std::string GetName() const override {
        return "Encrypted(" + m_baseProvider->GetName() + ")";
    }
    
    bool HasResource(const ResourceLocation& location) const override {
        return m_baseProvider->HasResource(location);
    }
    
    std::optional<ResourceMetadata> GetMetadata(const ResourceLocation& location) const override {
        return m_baseProvider->GetMetadata(location);
    }
    
    std::vector<ResourceLocation> ListResources(
        const std::string& namespace_id = "",
        ResourceType type = ResourceType::UNKNOWN
    ) const override {
        return m_baseProvider->ListResources(namespace_id, type);
    }
    
private:
    std::vector<uint8_t> DecryptData(const std::vector<uint8_t>& encryptedData, 
                                   const std::string& key) {
        // Implement your encryption/decryption algorithm
        std::vector<uint8_t> decryptedData = encryptedData;
        
        // Simple XOR encryption (use proper encryption in production)
        for (size_t i = 0; i < decryptedData.size(); ++i) {
            decryptedData[i] ^= key[i % key.length()];
        }
        
        return decryptedData;
    }
};
```

---

## Troubleshooting & FAQ

### Common Issues and Solutions

#### 1. Resources Not Found

**Problem**: `GetResource()` returns null or throws "Resource not found" exception.

**Solutions**:
- Verify the ResourceLocation format: `namespace:path`
- Check that the namespace is properly configured in ResourceConfig
- Ensure the file exists in the expected directory
- Verify file extensions are supported and files have proper extensions
- Enable debug logging: `config.logResourceLoads = true`

```cpp
// Debug resource discovery
resourceSystem.ScanResources([](const std::string& current, size_t scanned) {
    std::cout << "Scanning: " << current << " (found: " << scanned << ")" << std::endl;
});

// List all available resources
auto allResources = resourceSystem.ListResources();
for (const auto& location : allResources) {
    std::cout << "Available: " << location.ToString() << std::endl;
}
```

#### 2. Poor Loading Performance

**Problem**: Frame rate drops during resource loading.

**Solutions**:
- Use async loading for large resources: `GetResourceAsync()`
- Adjust performance limits in ResourceConfig
- Implement preloading for frequently used resources
- Monitor performance stats and tune accordingly

```cpp
// Tune performance limits
config.performanceLimits.maxLoadAttemptsPerFrame = 3;
config.performanceLimits.maxBytesPerFrame = 5 * 1024 * 1024; // 5MB
config.performanceLimits.maxLoadTimePerFrame = 0.003; // 3ms

// Use async loading for large files
if (estimatedSize > 1024 * 1024) { // 1MB
    auto future = resourceSystem.GetResourceAsync(location);
    // Continue with other work, check future later
}
```

#### 3. Memory Usage Issues

**Problem**: High memory usage or out-of-memory errors.

**Solutions**:
- Reduce cache size limits
- Enable cache compression
- Implement resource streaming for large worlds
- Monitor cache statistics and tune eviction thresholds

```cpp
// Reduce memory usage
config.maxCacheSize = 256 * 1024 * 1024; // 256MB instead of 512MB
config.cacheEvictionThreshold = 0.7f; // Start evicting earlier
config.compressCache = true; // Enable compression

// Monitor memory usage
auto stats = resourceSystem.GetCacheStats();
if (stats.totalSize > config.maxCacheSize * 0.9f) {
    // Manually clear some resources
    resourceSystem.UnloadResource(largeResourceLocation);
}
```

#### 4. Hot Reload Not Working

**Problem**: Modified files are not automatically reloaded.

**Solutions**:
- Ensure hot reload is enabled: `config.enableHotReload = true`
- Check file modification time precision on your platform
- Verify the resource system Update() is called regularly
- Test with simple file modifications

```cpp
// Enable hot reload debugging
config.enableHotReload = true;
config.hotReloadCheckInterval = 0.5f; // Check more frequently
config.logResourceLoads = true; // Log reload events

// In your main loop
resourceSystem.Update();
auto reloadedCount = resourceSystem.CheckAndReloadModifiedResources();
if (reloadedCount > 0) {
    std::cout << "Reloaded " << reloadedCount << " resources" << std::endl;
}
```

#### 5. Async Loading Deadlocks

**Problem**: Async resource loading appears to hang.

**Solutions**:
- Check worker thread count configuration
- Ensure proper future handling and cleanup
- Monitor async queue size
- Avoid blocking operations in resource loaders

```cpp
// Monitor async loading
auto perfStats = resourceSystem.GetPerformanceStats();
if (perfStats.asyncQueueSize > 100) {
    std::cout << "Large async queue: " << perfStats.asyncQueueSize << std::endl;
}

// Increase worker threads if needed
config.loadThreadCount = std::min(4u, std::thread::hardware_concurrency());

// Proper future handling
auto future = resourceSystem.GetResourceAsync(location);
if (future.wait_for(std::chrono::seconds(5)) == std::future_status::timeout) {
    std::cerr << "Async loading timeout for: " << location.ToString() << std::endl;
}
```

### Frequently Asked Questions

#### Q: Can I use custom file extensions?

A: Yes, add custom extension mappings to ResourceConfig:

```cpp
ResourceConfig::ExtensionMapping customMapping;
customMapping.extension = ".myformat";
customMapping.type = ResourceType::BINARY;
config.extensionMappings.push_back(customMapping);
```

#### Q: How do I implement resource dependencies?

A: Use ResourceMetadata dependencies field and implement in custom loaders:

```cpp
// In your custom loader
ResourcePtr Load(const ResourceMetadata& metadata, const std::vector<uint8_t>& data) override {
    // Parse dependencies from resource data
    std::vector<ResourceLocation> deps = ParseDependencies(data);
    const_cast<ResourceMetadata&>(metadata).dependencies = deps;
    
    // Load dependencies first
    for (const auto& dep : deps) {
        m_resourceSystem.GetResource(dep);
    }
    
    return CreateResource(metadata, data);
}
```

#### Q: Can I load resources from network or archives?

A: Yes, implement custom ResourceProvider:

```cpp
class NetworkResourceProvider : public IResourceProvider {
    // Implement network-based resource loading
    std::vector<uint8_t> ReadResource(const ResourceLocation& location) override {
        return DownloadResource(location);
    }
};

resourceSystem.AddResourceProvider(std::make_shared<NetworkResourceProvider>());
```

#### Q: How do I handle localized resources?

A: Use namespace or path patterns for different languages:

```cpp
// Language-specific namespaces
config.AddNamespace("text_en", "localization/en");
config.AddNamespace("text_es", "localization/es");

// Or path-based approach
ResourceLocation englishText("game", "text/en/menu_strings");
ResourceLocation spanishText("game", "text/es/menu_strings");
```

#### Q: What's the best way to preload resources?

A: Use namespace preloading or manual preloading:

```cpp
// Automatic namespace preloading
config.EnableNamespacePreload("game", {"textures/ui/*", "audio/sfx/*"});

// Manual preloading with progress
std::vector<ResourceLocation> criticalResources = {
    ResourceLocation("game", "textures/ui/main_menu"),
    ResourceLocation("game", "audio/music/theme")
};
resourceSystem.PreloadResources(criticalResources, 
    [](size_t loaded, size_t total) {
        std::cout << "Progress: " << (loaded * 100 / total) << "%" << std::endl;
    });
```

#### Q: How do I optimize for mobile platforms?

A: Configure for lower memory usage and enable compression:

```cpp
ResourceConfig mobileConfig;
mobileConfig.maxCacheSize = 128 * 1024 * 1024; // 128MB
mobileConfig.maxCachedResources = 500;
mobileConfig.compressCache = true;
mobileConfig.cacheEvictionThreshold = 0.6f; // Aggressive eviction
mobileConfig.enableParallelLoading = false; // Single-threaded on some mobile devices
```

#### Q: Can I encrypt/decrypt resources automatically?

A: Yes, use a wrapping ResourceProvider:

```cpp
auto fileProvider = std::make_shared<FileSystemResourceProvider>(assetPath, "FileSystem");
auto encryptedProvider = std::make_shared<EncryptedResourceProvider>(fileProvider, encryptionKey);
resourceSystem.AddResourceProvider(encryptedProvider);
```

### Debug Configuration

For troubleshooting, enable comprehensive logging:

```cpp
ResourceConfig debugConfig;

// Enable all debug options
debugConfig.logResourceLoads = true;
debugConfig.logCacheMisses = true;
debugConfig.logCacheEvictions = true;
debugConfig.validateResourcePaths = true;
debugConfig.printScanResults = true;
debugConfig.traceResourceDependencies = true;

// Verbose performance monitoring
debugConfig.performanceLimits.maxLoadAttemptsPerFrame = 1; // Force detailed monitoring
```

This configuration will provide detailed logging to help identify issues with resource loading, caching, and performance.
# Atlas Documentation

The **AtlasSystem** is a comprehensive texture atlas management system for the Eurekiel Engine that follows Minecraft/NeoForge patterns. It provides efficient texture packing, cross-namespace resource handling, and runtime atlas generation with PNG export capabilities.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Core Components](#core-components)
- [Configuration](#configuration)
- [Usage Examples](#usage-examples)
- [Best Practices](#best-practices)
- [Performance Characteristics](#performance-characteristics)
- [Integration](#integration)
- [API Reference](#api-reference)

## Overview

The AtlasSystem enables efficient management of multiple texture atlases by type (blocks, items, particles, etc.) with cross-namespace texture merging capabilities. It automatically packs textures from different namespaces into optimized atlases and provides ResourceLocation-based sprite lookup functionality.

### Key Features

- **Multi-Atlas Support**: Separate atlases by type (blocks, items, particles)
- **Cross-Namespace Merging**: Combines textures from different mods/namespaces
- **Runtime Generation**: Dynamic atlas building with PNG export for debugging
- **Resolution Consistency**: Enforces uniform texture resolution within atlases
- **ResourceLocation Lookup**: Minecraft-style sprite identification system
- **Memory Efficient**: Optimized texture packing algorithms
- **Hot Reload Support**: Integration with ResourceSubsystem for live updates

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   AtlasManager  │    │  TextureAtlas   │    │  ImageResource  │
│                 │    │                 │    │                 │
│ Multi-atlas     │───▶│ Single atlas    │───▶│ Individual      │
│ coordination    │    │ management      │    │ texture data    │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  AtlasConfig    │    │  Sprite Lookup  │    │   ImageLoader   │
│                 │    │                 │    │                 │
│ Atlas settings  │    │ UV coordinate   │    │ PNG/JPG/BMP/TGA │
│ per type        │    │ mapping         │    │ format support  │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Integration with Engine Systems

```
┌─────────────────────────────────────────────────────────────┐
│                    Eurekiel Engine                          │
├─────────────────┬─────────────────┬─────────────────────────┤
│ ResourceSubsystem│ RegisterSubsystem│     AtlasSystem        │
│                 │                 │                         │
│ • Resource      │ • Type          │ • Multi-atlas management│
│   discovery     │   registration  │ • Cross-namespace merge │
│ • Hot reload    │ • Namespace     │ • Sprite lookup        │
│ • File watching │   management    │ • PNG export           │
│                 │                 │                         │
└─────────────────┴─────────────────┴─────────────────────────┘
                           │
                           ▼
                ┌─────────────────┐
                │   Game Logic    │
                │                 │
                │ • Sprite access │
                │ • UV mapping    │
                │ • Rendering     │
                └─────────────────┘
```

## Core Components

### 1. ImageResource

Extends the engine's `IResource` interface to handle image data with support for multiple formats.

**Key Features:**
- Support for PNG, JPG, JPEG, BMP, TGA formats
- Integration with stb_image for loading
- Metadata preservation for resource tracking
- Memory-efficient image storage

**Usage:**
```cpp
auto imageResource = std::make_shared<ImageResource>(metadata, std::move(imagePtr));
```

### 2. ImageLoader

Resource loader that handles image file loading and integrates with the ResourceSubsystem.

**Supported Extensions:**
- `.png` - Portable Network Graphics
- `.jpg/.jpeg` - JPEG format
- `.bmp` - Bitmap format  
- `.tga` - Targa format

### 3. TextureAtlas

Manages a single texture atlas with sprite packing and PNG export capabilities.

**Key Methods:**
```cpp
bool BuildAtlas(const std::vector<std::shared_ptr<ImageResource>>& images);
bool ExportToPNG(const std::string& filename) const;
std::optional<SpriteInfo> GetSprite(const ResourceLocation& location) const;
```

### 4. AtlasManager

Coordinates multiple texture atlases and provides unified sprite lookup across all atlases.

**Configuration Example:**
```cpp
AtlasManager manager;
manager.AddAtlasConfig("blocks", AtlasConfig{16, true, false});
manager.AddAtlasConfig("items", AtlasConfig{16, true, false});
```

### 5. AtlasConfig

Configuration structure for individual atlas settings.

```cpp
struct AtlasConfig {
    int requiredResolution = 16;    // Texture resolution requirement
    bool autoScale = true;          // Auto-scale mismatched textures
    bool rejectMismatched = false;  // Reject wrong resolution textures
};
```

## Configuration

### Atlas Configuration

Configure different atlas types with specific requirements:

```cpp
AtlasConfig blocksConfig;
blocksConfig.requiredResolution = 16;  // All block textures must be 16x16
blocksConfig.autoScale = true;         // Scale non-conforming textures
blocksConfig.rejectMismatched = false; // Don't reject wrong sizes

AtlasConfig itemsConfig;  
itemsConfig.requiredResolution = 16;   // All item textures must be 16x16
itemsConfig.autoScale = true;
itemsConfig.rejectMismatched = false;
```

### ResourceSubsystem Integration

Ensure proper namespace configuration in your application:

```cpp
ResourceConfig resourceConfig;
resourceConfig.baseAssetPath = ".enigma/assets";
resourceConfig.AddNamespace("game", "");        // Resolves to .enigma/assets/game
resourceConfig.AddNamespace("featuretest", ""); // Resolves to .enigma/assets/featuretest
```

## Usage Examples

### Basic Atlas Setup

```cpp
// 1. Register ImageLoader with ResourceSubsystem
auto imageLoader = std::make_shared<ImageLoader>();
resourceSubsystem->RegisterLoader(imageLoader);

// 2. Create and configure AtlasManager
AtlasManager atlasManager;
atlasManager.AddAtlasConfig("blocks", AtlasConfig{16, true, false});
atlasManager.AddAtlasConfig("items", AtlasConfig{16, true, false});

// 3. Build atlases from discovered textures
auto textures = resourceSubsystem->ListResources("featuretest", ResourceType::TEXTURE);
bool success = atlasManager.BuildAtlases(textures);

// 4. Export atlases for debugging
atlasManager.ExportAtlas("blocks", "debug/atlas_blocks.png");
atlasManager.ExportAtlas("items", "debug/atlas_items.png");
```

### Sprite Lookup

```cpp
// Look up a specific sprite
ResourceLocation stoneLocation("featuretest", "textures/block/stone");
auto spriteInfo = atlasManager.GetSprite(stoneLocation);

if (spriteInfo.has_value()) {
    float u1 = spriteInfo->uvMin.x;
    float v1 = spriteInfo->uvMin.y;
    float u2 = spriteInfo->uvMax.x;
    float v2 = spriteInfo->uvMax.y;
    
    // Use UV coordinates for rendering
    SetTextureCoordinates(u1, v1, u2, v2);
}
```

### Cross-Namespace Pattern Matching

```cpp
// Find all block textures across all namespaces
std::vector<std::shared_ptr<ImageResource>> blockTextures;

for (const auto& ns : {"game", "mod1", "mod2", "featuretest"}) {
    auto nsTextures = resourceSubsystem->ListResources(ns, ResourceType::TEXTURE);
    
    for (const auto& texture : nsTextures) {
        if (texture->GetMetadata().location.path.find("textures/block/") == 0) {
            blockTextures.push_back(std::static_pointer_cast<ImageResource>(texture));
        }
    }
}
```

## Best Practices

### 1. Texture Organization

Structure your assets following Minecraft conventions:

```
assets/
├── namespace1/
│   └── textures/
│       ├── block/
│       │   ├── stone.png
│       │   ├── dirt.png
│       │   └── grass_block_top.png
│       ├── item/
│       │   ├── wooden_sword.png
│       │   └── torch_item.png
│       └── particle/
│           └── flame.png
└── namespace2/
    └── textures/
        └── block/
            └── custom_block.png
```

### 2. Resolution Consistency

- Use consistent texture resolutions within each atlas type
- 16x16 is recommended for most block and item textures
- Configure `autoScale = true` for automatic resolution normalization
- Set `rejectMismatched = false` unless strict validation is required

### 3. Performance Optimization

- Build atlases once during initialization, not every frame
- Use sprite lookup caching for frequently accessed textures
- Enable hot reload only during development
- Export PNG files only for debugging purposes

### 4. Memory Management

- Monitor total atlas memory usage via `GetTotalAtlasMemory()`
- Use appropriate atlas sizes (powers of 2: 256x256, 512x512, 1024x1024)
- Consider texture streaming for very large atlas collections

## Performance Characteristics

### Atlas Building Performance

| Texture Count | Atlas Size | Build Time | Memory Usage |
|---------------|------------|------------|--------------|
| 100 textures  | 256x256    | ~50ms      | 256KB        |
| 500 textures  | 512x512    | ~200ms     | 1MB          |
| 1000 textures | 1024x1024  | ~400ms     | 4MB          |

### Lookup Performance

- **Sprite lookup**: O(1) via unordered_map
- **Pattern matching**: O(n) where n = texture count
- **Atlas building**: O(n log n) for optimal packing

### Memory Efficiency

- **Packing efficiency**: Typically 50-80% depending on texture sizes
- **Memory overhead**: ~10% for metadata and lookup structures
- **Export overhead**: Temporary, only during PNG generation

## Integration

### With ResourceSubsystem

```cpp
// Register ImageLoader during application startup
auto resourceSubsystem = std::make_unique<ResourceSubsystem>(resourceConfig);
auto imageLoader = std::make_shared<ImageLoader>();
resourceSubsystem->RegisterLoader(imageLoader);
```

### With Rendering System

```cpp
// Get sprite UV coordinates for rendering
auto sprite = atlasManager.GetSprite(ResourceLocation("game", "textures/block/stone"));
if (sprite.has_value()) {
    renderer->SetTextureUV(sprite->uvMin, sprite->uvMax);
    renderer->DrawQuad();
}
```

### Testing Integration

```cpp
// Test atlas functionality
void RunTest_AtlasSystem() {
    auto* resourceSubsystem = GEngine->GetSubsystem<ResourceSubsystem>();
    
    // Register ImageLoader
    auto imageLoader = std::make_shared<ImageLoader>();
    resourceSubsystem->RegisterLoader(imageLoader);
    
    // Setup AtlasManager
    AtlasManager atlasManager;
    atlasManager.AddAtlasConfig("blocks", AtlasConfig{16, true, false});
    atlasManager.AddAtlasConfig("items", AtlasConfig{16, true, false});
    
    // Build and test atlases
    auto textures = resourceSubsystem->ListResources("featuretest", ResourceType::TEXTURE);
    bool success = atlasManager.BuildAtlases(textures);
    
    // Verify sprite lookup
    auto sprite = atlasManager.GetSprite(ResourceLocation("featuretest", "textures/block/stone"));
    assert(sprite.has_value());
    
    // Export for debugging
    atlasManager.ExportAtlas("blocks", "debug/atlas_blocks.png");
}
```

## API Reference

### AtlasManager

```cpp
class AtlasManager {
public:
    // Configuration
    void AddAtlasConfig(const std::string& name, const AtlasConfig& config);
    
    // Atlas building
    bool BuildAtlases(const std::vector<std::shared_ptr<IResource>>& allTextures);
    
    // Sprite lookup
    std::optional<SpriteInfo> GetSprite(const ResourceLocation& location) const;
    
    // Export functionality
    bool ExportAtlas(const std::string& atlasName, const std::string& filename) const;
    
    // Statistics
    size_t GetAtlasCount() const;
    size_t GetTotalSpriteCount() const;
    size_t GetTotalAtlasMemory() const;
};
```

### TextureAtlas

```cpp
class TextureAtlas {
public:
    // Atlas building
    bool BuildAtlas(const std::vector<std::shared_ptr<ImageResource>>& images);
    
    // Sprite lookup
    std::optional<SpriteInfo> GetSprite(const ResourceLocation& location) const;
    
    // Export
    bool ExportToPNG(const std::string& filename) const;
    
    // Properties
    int GetWidth() const;
    int GetHeight() const;
    size_t GetSpriteCount() const;
    float GetPackingEfficiency() const;
};
```

### ResourceLocation

```cpp
struct ResourceLocation {
    std::string nameSpace;
    std::string path;
    
    ResourceLocation(const std::string& ns, const std::string& p);
    std::string ToString() const;
};
```

### SpriteInfo

```cpp
struct SpriteInfo {
    ResourceLocation location;
    Vec2 uvMin;  // Top-left UV coordinate
    Vec2 uvMax;  // Bottom-right UV coordinate
    int width;   // Sprite width in pixels
    int height;  // Sprite height in pixels
};
```

---

## Conclusion

The AtlasSystem provides a robust, efficient solution for texture atlas management in the Eurekiel Engine. By following Minecraft/NeoForge patterns, it ensures compatibility with existing asset pipelines while providing modern features like cross-namespace merging and runtime atlas generation.

For additional examples and advanced usage patterns, refer to the `Test_AtlasSystem.cpp` implementation in the test suite.
# Smart Interior Styler - Architecture Guide

## Overview

Smart Interior Styler follows a **layered architecture pattern** with clear separation of concerns:

```
┌─────────────────────────────────────┐
│         Presentation Layer          │
│    (Screens & Widgets)              │
└───────────────┬─────────────────────┘
                │
┌───────────────▼─────────────────────┐
│      State Management Layer          │
│    (Provider & ChangeNotifier)      │
└───────────────┬─────────────────────┘
                │
┌───────────────▼─────────────────────┐
│        Domain/Business Logic        │
│           (Services)                │
└───────────────┬─────────────────────┘
                │
┌───────────────▼─────────────────────┐
│         Data Layer                  │
│   (Storage & External APIs)         │
└─────────────────────────────────────┘
```

## Architecture Layers

### 1. Presentation Layer (UI)

**Location**: `lib/screens/` and `lib/widgets/`

**Responsibility**: 
- Display data to users
- Handle user interactions
- Delegate business logic to providers

**Key Components**:
- `HomeScreen`: Landing page with quick actions
- `EditorScreen`: Design editing interface
- `GalleryScreen`: Browse all designs
- `HistoryScreen`: View history and favorites
- `ColorPaletteWidget`: Color selection component
- `BeforeAfterSliderWidget`: Image comparison
- `ColorPickerDialog`: Custom color picker dialog

**Design Pattern**:
- Stateless widgets for UI rendering
- Stateful widgets for local UI state
- Consumer widgets to access providers

### 2. State Management Layer

**Location**: `lib/providers/`

**Responsibility**:
- Manage application state
- Provide data to UI layer
- Handle state transitions
- Notify listeners of changes

**Key Providers**:

#### ImageProvider
```dart
- manages uploaded/captured images
- handles image processing
- stores current image reference
```

#### ColorProvider
```dart
- manages color suggestions
- tracks selected colors
- generates color harmonies
- handles palette generation
```

#### DesignProvider
```dart
- manages current design being edited
- tracks applied modifications
- handles save/update operations
- manages design metadata
```

#### HistoryProvider
```dart
- manages all saved designs
- tracks favorites
- maintains design history
- provides search/filter capabilities
```

#### AppThemeProvider
```dart
- manages app theme (light/dark)
- handles text scaling
- provides theme data
- persists preferences
```

**Design Pattern**: Provider pattern with ChangeNotifier for reactive updates

### 3. Domain/Business Logic Layer

**Location**: `lib/services/`

**Responsibility**:
- Implement core business logic
- Handle complex operations
- Abstract external dependencies
- Provide reusable functionality

**Key Services**:

#### ImageService
```dart
- pick/capture images
- process image data
- extract dominant colors
- create thumbnails
- apply color overlays
- detect room types
```

#### ColorService
```dart
- generate color suggestions
- calculate color harmonies
- compute complementary colors
- analyze color relationships
- validate color theory principles
```

#### StorageService
```dart
- save designs to local storage
- retrieve saved designs
- manage favorites
- maintain history
- provide search capabilities
- handle data persistence
```

#### ShareService
```dart
- share designs via social media
- generate share messages
- handle different platforms
- format shareable content
```

**Design Pattern**: Singleton pattern for service instances, facade pattern for complex operations

### 4. Data Layer

**Location**: `lib/models/`

**Responsibility**:
- Define data structures
- Handle serialization/deserialization
- Manage data persistence
- Provide data access methods

**Key Models**:

#### Design
```dart
- Unique identifier
- Original/edited image paths
- Applied theme
- Design metadata (name, description)
- Timestamps
- Favorite status
- Room type information
- Applied colors list
```

#### DesignTheme
```dart
- Theme enumeration
- Color palettes
- Theme descriptions
- Display names
```

#### ColorSuggestion
```dart
- Color value
- Name and description
- Category classification
- Confidence score
- Recommended usage
- Color harmony calculations
```

#### InteriorImage
```dart
- File path and metadata
- Dominant colors
- Dimension information
- Room type detection
- Upload timestamp
- Image orientation
```

## Data Flow

### Image Upload Flow
```
User Input (HomeScreen)
    ↓
ImageProvider.pickImageFromGallery()
    ↓
ImageService.processImage()
    ↓
Extract metadata (colors, size, orientation)
    ↓
Store in ImageProvider.currentImage
    ↓
Notify listeners
    ↓
Navigate to EditorScreen
    ↓
Display image in UI
```

### Design Creation & Editing Flow
```
EditorScreen initialization
    ↓
DesignProvider.createNewDesign()
    ↓
ColorProvider.generatePaletteFromImage()
    ↓
Display color suggestions
    ↓
User selects color
    ↓
ColorProvider.selectColor()
    ↓
DesignProvider.applyColorOverlay()
    ↓
ImageService applies color modification
    ↓
Update UI with edited image
    ↓
User saves design
    ↓
DesignProvider.saveDesign()
    ↓
StorageService.saveDesign()
    ↓
Persist to SharedPreferences
    ↓
Navigate back, notify success
```

### Design History Flow
```
App startup
    ↓
HistoryProvider.loadAllDesigns()
    ↓
StorageService.getAllDesigns()
    ↓
Deserialize from SharedPreferences
    ↓
Populate provider state
    ↓
UI rendered with design list
    ↓
User filters/searches
    ↓
HistoryProvider applies filtering logic
    ↓
Update UI with filtered results
```

## Design Patterns Used

### 1. Singleton Pattern
- Services are instantiated once and reused
- Example: `ImageService`, `ColorService`, `StorageService`

### 2. Provider Pattern
- State management using ChangeNotifier
- Reactive UI updates via `Consumer` widgets
- Clear separation of UI and logic

### 3. Repository Pattern
- StorageService acts as abstraction layer
- Hides implementation details of data persistence
- Easy to swap storage backends

### 4. Facade Pattern
- Services provide simplified interfaces
- Example: ColorService abstracts complex color math

### 5. Strategy Pattern
- Different color suggestion strategies
- Theme-based, image-based, harmony-based

### 6. Factory Pattern
- Model creation from serialized data
- Example: `Design.fromMap()`, `ColorSuggestion` creation

### 7. Dependency Injection
- Providers injected via MultiProvider
- Services accessed via Provider packages
- Loose coupling between layers

## State Management Flow

```
┌─────────────────────────────────────────────────────┐
│         User Interaction (UI Layer)                 │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│       Provider Method Call                         │
│  (context.read<ProviderType>().method())          │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│     Service Business Logic                          │
│  (ImageService, ColorService, etc.)               │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│     Update Provider State                          │
│  (Update properties)                               │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│     notifyListeners()                              │
│  (Trigger rebuild)                                 │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│    UI Rebuilds (Consumer Widget)                   │
│  (Display updated data)                            │
└─────────────────────────────────────────────────────┘
```

## Error Handling Strategy

### Approach
- Try-catch blocks in services
- Error messages stored in provider state
- User-friendly error display in UI
- Graceful degradation on failures

### Example
```dart
try {
  final image = await _imageService.pickImageFromGallery();
  _currentImage = image;
} catch (e) {
  _error = e.toString();
  notifyListeners();
}
```

## Performance Considerations

### Image Processing
- Image quality reduction (85% JPEG)
- Thumbnail generation for display
- Lazy loading of large lists
- Memory-efficient image handling

### State Management
- Provider updates only affected listeners
- Selective widget rebuilds with `Consumer`
- Efficient change detection

### Storage
- JSON serialization for compact storage
- Limited history to 50 items
- Lazy loading of design details

## Extension Points

### Adding New Features

#### 1. Add New Service
```dart
// Create lib/services/new_service.dart
class NewService {
  static final NewService _instance = NewService._internal();
  
  factory NewService() => _instance;
  NewService._internal();
  
  // Implement functionality
}

// Add to lib/services/services.dart export
export 'new_service.dart';
```

#### 2. Add New Provider
```dart
// Create lib/providers/new_provider.dart
class NewProvider extends ChangeNotifier {
  // State management logic
}

// Add to main.dart MultiProvider
ChangeNotifierProvider(create: (_) => NewProvider()),

// Add to lib/providers/providers.dart export
export 'new_provider.dart';
```

#### 3. Add New Screen
```dart
// Create lib/screens/new_screen.dart
class NewScreen extends StatelessWidget {
  // UI implementation
}

// Add to lib/screens/screens.dart export
export 'new_screen.dart';

// Add navigation from existing screen
Navigator.push(context, MaterialPageRoute(builder: (_) => NewScreen()));
```

## Testing Strategy

### Unit Tests
- Test service methods in isolation
- Test color calculations
- Test data serialization

### Widget Tests
- Test individual widgets
- Test user interactions
- Test state updates

### Integration Tests
- Test full user flows
- Test end-to-end functionality
- Test navigation

**Example Directory Structure**:
```
test/
├── unit/
│   ├── services/
│   │   ├── color_service_test.dart
│   │   └── image_service_test.dart
│   └── models/
│       ├── design_test.dart
│       └── color_suggestion_test.dart
├── widget/
│   ├── color_palette_widget_test.dart
│   └── before_after_slider_test.dart
└── integration/
    └── design_flow_test.dart
```

## Code Organization Best Practices

### Import Organization
```dart
// 1. Dart imports
import 'dart:io';

// 2. Package imports  
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

// 3. Relative imports
import '../models/models.dart';
import '../services/services.dart';
```

### File Naming
- `snake_case` for file names
- `PascalCase` for class names
- One class per file (except models)
- Export files for easy imports

### Comment Structure
```dart
/// This is a public API method
/// 
/// It does something important with [parameter].
/// Returns a [SomeType].
void publicMethod(String parameter) {
  // Implementation with inline comments for complex logic
}
```

## Debugging Tips

### Enable Debug Logging
```dart
// In services
print('DEBUG: Processing image...');

// In providers
final result = service.method();
print('DEBUG: Result: $result');
notifyListeners();
```

### Use Provider DevTools
```bash
flutter pub global activate provider_assistant
provider_assistant start
```

### Check State
```dart
// In build method
Consumer<SomeProvider>(
  builder: (context, provider, _) {
    print('Current state: ${provider.state}');
    return const SizedBox();
  },
);
```

## Migration Guide

### From Old to V2 (Future)
- [Migration steps will go here]
- [Deprecation notices]
- [Update instructions]

---

**Last Updated**: 2026-04-07  
**Architecture Version**: 1.0

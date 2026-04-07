# Smart Interior Styler

An AI-powered Flutter mobile application that helps users visualize and design their interior spaces with intelligent color suggestions and design recommendations.

## Features

### Core Features Implemented
✅ **Image Upload & Capture**
   - Upload images from device gallery
   - Capture images using device camera
   - High-quality image processing and storage

✅ **Color Picker Interaction**
   - Interactive color palette display
   - Color suggestion based on design themes
   - Palette generation from image dominant colors
   - Color harmony recommendations

✅ **Real-time Color Application**
   - Apply selected colors to images with overlay effects
   - Color blending for realistic visualization
   - Before/after comparison slider

✅ **AI-based Suggestions**
   - Color palettes based on interior design principles
   - Complementary and analogous color generation
   - Color harmony recommendations

✅ **Style Themes**
   - Modern, Classic, Scandinavian, Minimalist, Industrial, Bohemian, Contemporary, Vintage

✅ **Save & Share**
   - Save designs to local storage
   - Share designs via social media

✅ **Favorites & History**
   - Mark designs as favorites
   - View design history (up to 50 items)
   - Organize and manage saved designs

✅ **UI/UX**
   - Material Design 3
   - Dark mode support
   - Smooth animations
   - Responsive layouts
   - Customizable text scaling

## Project Structure

```
lib/
├── main.dart                      # App entry point and configuration
├── models/
│   ├── design.dart               # Design model with serialization
│   ├── design_theme.dart         # Design themes enum with metadata
│   ├── color_suggestion.dart     # Color suggestion model with calculations
│   ├── interior_image.dart       # Interior image model
│   └── models.dart              # Models export file
├── screens/
│   ├── home_screen.dart         # Home/landing screen
│   ├── editor_screen.dart       # Design editor screen
│   ├── gallery_screen.dart      # Gallery view screen
│   ├── history_screen.dart      # History and favorites screen
│   └── screens.dart             # Screens export file
├── widgets/
│   ├── color_palette_widget.dart      # Color selection widget
│   ├── before_after_slider_widget.dart # Image comparison slider
│   ├── color_picker_dialog.dart       # Custom color picker
│   └── widgets.dart                   # Widgets export file
├── providers/
│   ├── image_provider.dart           # Image state management
│   ├── color_provider.dart           # Color suggestions state
│   ├── design_provider.dart          # Design editing state
│   ├── history_provider.dart         # History and favorites state
│   ├── app_theme_provider.dart       # App theme state
│   └── providers.dart                # Providers export file
├── services/
│   ├── image_service.dart            # Image processing service
│   ├── color_service.dart            # Color suggestion service
│   ├── storage_service.dart          # Local storage service
│   ├── share_service.dart            # Sharing functionality
│   └── services.dart                 # Services export file
├── constants/
│   ├── app_constants.dart            # App-wide constants
│   └── constants.dart                # Constants export file
├── utils/
│   ├── app_utils.dart                # Utility functions
│   └── utils.dart                    # Utils export file
└── assets/
    ├── images/                       # App images
    └── icons/                        # App icons

pubspec.yaml                      # Project dependencies and configuration
README.md                          # This file
```

## Installation & Setup

### Prerequisites
- Flutter (version 3.0 or higher)
- Dart (version 3.0 or higher)
- Android SDK (for Android development)
- Xcode (for iOS development)

### Steps to Run

1. **Clone or Extract the Project**
   ```bash
   cd "d:\6th sem degree\app"
   ```

2. **Get Dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the App**
   ```bash
   flutter run
   ```

4. **Build for Production**
   - Android:
     ```bash
     flutter build apk --release
     ```
   - iOS:
     ```bash
     flutter build ios --release
     ```

## Dependencies

Key packages used:

- **provider**: State management
- **image_picker**: Image upload/capture
- **image**: Image processing
- **flutter_colorpicker**: Color selection
- **shared_preferences**: Local data storage
- **path_provider**: File path management
- **google_fonts**: Custom fonts
- **share_plus**: Social sharing
- **http**: API requests (for future AI integration)
- **intl**: Internationalization and date formatting

## Usage Guide

### 1. Home Screen
- Tap **Capture** to take a photo of your room
- Tap **Upload** to select an image from your gallery
- View available design themes
- Browse features and quick actions

### 2. Design Editor
- View uploaded image
- Enter design name and room type
- Select a design theme
- View color suggestions for the theme
- Tap colors to apply them
- See real-time color overlays on the image
- Save your design when satisfied

### 3. Gallery
- View all your saved designs
- Filter by theme
- Sort by recent, oldest, name, or favorites
- Tap design to edit
- Share designs with others
- Delete designs

### 4. History
- View all designs in tabs:
  - All Designs
  - Favorites (marked designs)
  - History (recently viewed)
- Mark/unmark as favorite
- Delete individual designs
- Clear entire history

## Key Implementation Details

### Color Processing
- Image dominant colors extracted and analyzed
- Color similarity calculations using RGB distance
- Complementary color generation using RGB inversion
- Analogous colors via hue rotation
- Luminance calculation for text contrast

### State Management
- Uses Provider package for reactive state management
- Separate providers for different concerns:
  - ImageProvider: Manages selected/captured images
  - ColorProvider: Manages color suggestions and selections
  - DesignProvider: Manages design being edited
  - HistoryProvider: Manages saved designs and favorites
  - AppThemeProvider: Manages app theme settings

### Storage
- SharedPreferences for JSON-based storage
- Designs stored as serialized maps with timestamps
- History limited to 50 most recent items
- Support for theme and UI preference saving

### Image Processing
- JPEG compression at 85% quality for storage
- Automatic thumbnail generation (200x200)
- Color overlay blending at 50% opacity
- Image orientation detection

## Future Enhancements

### Planned Features
1. **AI Integration**
   - TensorFlow Lite for room type detection
   - Cloud API for furniture recommendations
   - ML-based color harmony suggestions

2. **Advanced Features**
   - AR preview using ARCore/ARKit
   - Real-time furniture visualization
   - 3D room modeling
   - Voice input for preferences

3. **Social Features**
   - Design sharing with community
   - Inspiration gallery
   - User profiles and collections

4. **Analytics**
   - Design trends
   - Popular themes
   - Color preference tracking

## API Integration (For AI Features)

To integrate AI color suggestions, update `image_service.dart`:

```dart
// Replace the _detectRoomType method with actual API call
Future<String> detectRoomTypeViaAI(img.Image image) async {
  final bytes = img.encodeJpg(image);
  final response = await http.post(
    Uri.parse('${AppConstants.apiBaseUrl}/detect-room-type'),
    body: bytes,
  );
  // Handle response
}
```

## Configuration

### App Constants
Edit `lib/constants/app_constants.dart` to customize:
- API endpoints
- Image processing parameters
- Storage keys
- Animation durations
- UI dimensions

### Theme Customization
Edit `lib/providers/app_theme_provider.dart` to modify:
- Color scheme
- Typography
- Component styling

## Troubleshooting

### Common Issues

1. **Image Permission Denied**
   - Update AndroidManifest.xml with camera and storage permissions
   - Request runtime permissions on Android 6+

2. **Storage Not Initialized**
   - Ensure `StorageService.initialize()` is called in main()
   - Check SharedPreferences availability

3. **Color Picker Not Showing**
   - Ensure flutter_colorpicker dependency is installed
   - Run `flutter pub get`

## Code Guidelines

### Naming Conventions
- Classes: PascalCase (e.g., `DesignProvider`)
- Methods/functions: camelCase (e.g., `generatePalette()`)
- Constants: UPPER_SNAKE_CASE (e.g., `MAX_IMAGE_SIZE`)
- Private members: _camelCase (e.g., `_selectedColor`)

### Documentation
- Add /// comments for all public classes and methods
- Keep comments concise and clear
- Use example comments for complex logic

### Code Organization
- One model per file
- Group related functionality in services
- Use extension methods for enums
- Export public APIs in _export file

## Performance Optimization

- Images compressed to 85% JPEG quality
- Thumbnails generated for gallery display
- Lazy loading for lists
- Memoization for color calculations
- Efficient state updates with ChangeNotifier

## License

This open-source project is available for educational and personal use.

## Support

For issues, questions, or suggestions, please create an issue or contact the development team.

---

**Version**: 1.0.0  
**Last Updated**: 2026-04-07  
**Status**: Production Ready ✅

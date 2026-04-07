# Getting Started with Smart Interior Styler

This guide will help you quickly set up and run the Smart Interior Styler app.

## Quick Start (5 minutes)

### Prerequisites Check
```bash
# Check Flutter installation
flutter --version

# Should show: Flutter 3.0.0 or higher

# Check Dart installation
dart --version

# Should show: Dart SDK version 3.0.0 or higher
```

### Setup Steps

1. **Navigate to project directory**
   ```bash
   cd "d:\6th sem degree\app"
   ```

2. **Get all dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

4. **Run on specific device**
   ```bash
   # List available devices
   flutter devices
   
   # Run on specific device
   flutter run -d <device_id>
   ```

## Project Structure Quick Reference

```
app/
├── lib/
│   ├── main.dart                 ← Start here
│   ├── screens/                  ← UI Screens
│   ├── widgets/                  ← Reusable Components
│   ├── providers/                ← State Management
│   ├── services/                 ← Business Logic
│   ├── models/                   ← Data Models
│   ├── utils/                    ← Helper Functions
│   └── constants/                ← App Constants
├── pubspec.yaml                  ← Dependencies
├── README.md                      ← Full Documentation
└── ARCHITECTURE.md              ← Architecture Guide
```

## Key Features to Try

### 1. Upload an Image
```
Home Screen → Upload → Select image from gallery → See color suggestions
```

### 2. Design a Room
```
Upload → Editor Screen → Select Theme → Apply Colors → Save Design
```

### 3. View Your Designs
```
History Screen → View all saved designs → Mark favorites → Share
```

### 4. Explore Themes
```
Home Screen → Scroll down → View design themes → See color palettes
```

## Common Commands

### Development
```bash
# Run with verbose logging
flutter run -v

# Run in release mode
flutter run --release

# Run tests
flutter test

# Run with specific flavor/build variant
flutter run --flavor development
```

### Building
```bash
# Build for Android
flutter build apk --release

# Build Android App Bundle (for Play Store)
flutter build appbundle --release

# Build for iOS
flutter build ios --release

# Build Web (if enabled)
flutter build web --release
```

### Code Quality
```bash
# Check code formatting
dart format lib/

# Run linter
flutter analyze

# Fix formatting issues
dart format -i lib/

# Run tests with coverage
flutter test --coverage
```

### Cleaning
```bash
# Clean build artifacts
flutter clean

# Remove pods (iOS)
rm -rf ios/Pods
rm ios/Podfile.lock

# Upgrade packages
flutter pub upgrade
```

## Troubleshooting

### Issue: Dependencies not resolving
```bash
# Solution:
flutter pub get
flutter pub upgrade

# If still failing:
flutter clean
flutter pub get
```

### Issue: App crashes on startup
```bash
# Check logs:
flutter logs

# Rebuild:
flutter clean
flutter run
```

### Issue: Image picker not working
- **Android**: Check `android/app/src/main/AndroidManifest.xml` for permissions
- **iOS**: Check `ios/Runner/Info.plist` for camera/gallery permissions

### Issue: Storage not initialized
```dart
// Make sure this is in main.dart before runApp()
await StorageService().initialize();
```

### Issue: Provider not found error
- Ensure all providers are in `MultiProvider` in `main.dart`
- Check that all imports are correct

## File Navigation Tips

### To Add a New Screen
1. Create file in `lib/screens/`
2. Add export to `lib/screens/screens.dart`
3. Add navigation in existing screen

### To Add a New Service
1. Create file in `lib/services/`
2. Add export to `lib/services/services.dart`
3. Use in providers: `final service = ServiceName()`

### To Add a New Widget
1. Create file in `lib/widgets/`
2. Add export to `lib/widgets/widgets.dart`
3. Import where needed

## Development Tips

### Hot Reload
- Press `r` in terminal to hot reload (code changes)
- Press `R` for full app restart
- Works best for UI changes

### Debug Mode
- Tap anywhere 3 times to open debug menu
- Use `debugPrint()` for logging

### Memory Optimization
- Use `Provider.select()` for partial rebuilds
- Dispose controllers in `dispose()` method
- Clear large collections when unnecessary

## Environment Configuration

### API Configuration
Edit `lib/constants/app_constants.dart`:
```dart
static const String apiBaseUrl = 'YOUR_API_URL';
```

### Theme Customization
Edit `lib/providers/app_theme_provider.dart`:
- Modify `getLightTheme()` for light theme
- Modify `getDarkTheme()` for dark theme

### Image Processing
Edit `lib/services/image_service.dart`:
- Change `imageQuality` for compression level
- Adjust color extraction algorithm

## Next Steps

1. **Read Documentation**
   - README.md - Full feature documentation
   - ARCHITECTURE.md - Architecture details

2. **Explore Code**
   - Start with `main.dart`
   - Review `HomeScreen` for UI patterns
   - Check `ImageProvider` for state management

3. **Customize Features**
   - Add new design themes in `DesignTheme`
   - Implement new color suggestions in `ColorService`
   - Add more UI screens

4. **Integrate AI**
   - Replace color suggestion algorithms with ML
   - Add API integration in `ColorService`
   - Implement room detection in `ImageService`

## Performance Tips

### For Better Performance
```dart
// Use const constructors
const Widget = MyWidget();

// Use shouldRebuild in Consumer
Consumer<Provider>(
  builder: (context, provider, child) => child!,
  child: ExpensiveWidget(),
);

// Use selectors for partial state
Selector<Provider, SelectedType>(
  selector: (_, provider) => provider.selectedValue,
  builder: (context, selected, _) => Widget(),
);
```

### Memory Efficient Code
```dart
// Avoid rebuilding entire lists
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemWidget(items[index]),
);

// Clear resources
@override
void dispose() {
  controller.dispose();
  super.dispose();
}
```

## Testing Your Implementation

### Test Image Upload
```
1. Run app
2. Navigate to Home Screen
3. Tap "Upload" button
4. Select image from gallery
5. Check DebugPrints in console
6. Verify image appears on Editor Screen
```

### Test Color Application
```
1. Upload/capture image
2. Navigate to Editor
3. Scroll to color suggestions
4. Tap a color
5. Check color card appears selected
6. Verify "Apply Color" functionality
```

### Test Data Persistence
```
1. Create design
2. Save design
3. Close and reopen app
4. Navigate to History/Gallery
5. Verify design appears in list
```

## Useful Links

### Flutter Documentation
- [Flutter Docs](https://flutter.dev/docs)
- [Dart Language](https://dart.dev/guides)
- [Material Design](https://material.io/design)

### Package Documentation
- [Provider Package](https://pub.dev/packages/provider)
- [Image Picker](https://pub.dev/packages/image_picker)
- [Shared Preferences](https://pub.dev/packages/shared_preferences)

### Learning Resources
- [Flutter Code Examples](https://github.com/flutter/samples)
- [Flutter By Example](https://flutterbyexample.com)
- [Dart Pad](https://dartpad.dev)

## Getting Help

### Debug Information
When reporting issues, include:
```bash
# Get system info
flutter doctor -v

# Get dependency info
flutter pub outdated

# Get build info
flutter run --verbose
```

### Common Questions

**Q: How do I change the app name?**
A: Edit `pubspec.yaml` and update `name: smart_interior_styler`

**Q: How do I add custom fonts?**
A: Add font files to `assets/fonts/`, update `pubspec.yaml`, use in theme

**Q: How do I change app colors?**
A: Edit `AppThemeProvider.getLightTheme()` and `getDarkTheme()`

**Q: How do I add more design themes?**
A: Add to `DesignTheme` enum in `lib/models/design_theme.dart`

---

**Version**: 1.0.0  
**Last Updated**: 2026-04-07

Ready to develop? Start hacking! 🚀

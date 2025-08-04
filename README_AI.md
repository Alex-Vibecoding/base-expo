# Expo - AI Development Guide

This document provides a comprehensive overview of the Expo project structure and guidance for AI agents working on this codebase.

## Project Overview

This is a React Native Expo application built with:

- **Expo SDK 53** with new architecture enabled
- **React Native 0.79.5** and **React 19.0.0**
- **TypeScript** for type safety
- **Expo Router** for file-based navigation with Stack and Tab navigation
- **Expo Symbols** for iOS SF Symbols with Material Icons fallback
- **Expo Image** for optimized image handling
- **Expo Web Browser** for in-app browser functionality

## Project Structure

### Core Application Files

```
app/                          # Main application directory (file-based routing)
├── _layout.tsx              # Root layout with theme provider and stack navigation
├── +not-found.tsx           # 404/not found page
└── (tabs)/                  # Tab-based navigation group
    ├── _layout.tsx          # Tab layout configuration
    ├── index.tsx            # Home tab screen
    └── explore.tsx          # Explore tab screen
```

### Components Architecture

```
components/                   # Reusable UI components
├── Collapsible.tsx          # Collapsible content component with accordion behavior
├── ExternalLink.tsx         # Link component with in-app browser for native platforms
├── HapticTab.tsx           # Tab button with haptic feedback integration
├── HelloWave.tsx           # Animated wave emoji component
├── ParallaxScrollView.tsx  # Parallax scroll container with header image
├── ThemedText.tsx          # Text component with theme support (5 variants)
├── ThemedView.tsx          # View component with automatic background theming
└── ui/                     # Platform-specific UI components
    ├── IconSymbol.ios.tsx  # iOS SF Symbols implementation
    ├── IconSymbol.tsx      # Material Icons fallback for Android/web
    ├── TabBarBackground.ios.tsx  # iOS blur effect tab bar
    └── TabBarBackground.tsx      # Standard tab bar background
```

### Configuration & Constants

```
constants/
└── Colors.ts               # Theme color definitions (light/dark mode)

hooks/
├── useColorScheme.ts       # Color scheme detection (system preference)
├── useColorScheme.web.ts   # Web-specific color scheme handling
└── useThemeColor.ts        # Hook for resolving theme colors with fallbacks

assets/
├── fonts/
│   └── SpaceMono-Regular.ttf  # Custom monospace font
└── images/                 # App icons and images
    ├── icon.png           # App icon (multiple sizes)
    ├── adaptive-icon.png  # Android adaptive icon
    ├── favicon.png        # Web favicon
    ├── splash-icon.png    # Splash screen icon
    └── react-logo*.png    # Demo images (multiple densities)

scripts/
└── reset-project.js        # Script to reset app to blank state
```

### Configuration Files

- `app.json` - Expo configuration (app metadata, build settings, plugins)
- `package.json` - Dependencies and scripts
- `tsconfig.json` - TypeScript configuration with path mapping (@/ alias)
- `eslint.config.js` - ESLint rules with Expo preset

## Key Development Areas

### 1. Adding New Screens

**File-based routing** is used. Add new screens in the `app/` directory:

```
app/
├── profile.tsx             # Creates /profile route
├── settings/
│   ├── _layout.tsx        # Settings layout
│   ├── index.tsx          # /settings route
│   └── account.tsx        # /settings/account route
```

### 2. Navigation Structure

- **Root Layout** (`app/_layout.tsx`): Manages theme and root navigation
- **Tab Layout** (`app/(tabs)/_layout.tsx`): Configure bottom tabs here
- Add new tabs by:
  1. Creating new file in `app/(tabs)/`
  2. Adding `<Tabs.Screen>` configuration in `_layout.tsx`

### 3. Theming System

**Colors** (`constants/Colors.ts`):

```typescript
export const Colors = {
  light: {
    text: "#11181C",
    background: "#fff",
    tint: "#0a7ea4", // Primary brand color
    icon: "#687076", // Default icon color
    tabIconDefault: "#687076", // Inactive tab icon
    tabIconSelected: "#0a7ea4", // Active tab icon
  },
  dark: {
    text: "#ECEDEE",
    background: "#151718",
    tint: "#fff",
    icon: "#9BA1A6",
    tabIconDefault: "#9BA1A6",
    tabIconSelected: "#fff",
  },
};
```

**Themed Components**:

- `ThemedText` - Supports 5 types: `default`, `title`, `defaultSemiBold`, `subtitle`, `link`
- `ThemedView` - Automatically applies background color based on theme
- Custom components should use `useThemeColor(props, colorName)` hook
- Props `lightColor` and `darkColor` override theme defaults

### 4. Component Development

**Reusable Components** go in `components/`:

- Follow the existing pattern of themed components
- Use TypeScript interfaces for props
- Include platform-specific variants in `ui/` subdirectory

### 5. Icons and Assets

**Icons**:

- Use `IconSymbol` component with automatic platform selection
- iOS: Uses native SF Symbols via `expo-symbols`
- Android/Web: Uses Material Icons via `@expo/vector-icons`
- Icon mapping defined in `components/ui/IconSymbol.tsx`:
  ```typescript
  const MAPPING = {
    "house.fill": "home",
    "paperplane.fill": "send",
    "chevron.left.forwardslash.chevron.right": "code",
    "chevron.right": "chevron-right",
  };
  ```

**Images**:

- Use `expo-image` for optimized performance
- Place in `assets/images/`
- Support for @2x, @3x density variants
- Web favicon and app icons included

**Fonts**:

- Custom fonts in `assets/fonts/`
- Load via `useFonts` hook in root layout
- Currently includes SpaceMono for code/monospace text

## Common Modification Points

### Adding a New Tab

1. **Create screen file**: `app/(tabs)/newtab.tsx`
2. **Update tab layout**: Add to `app/(tabs)/_layout.tsx`:

```tsx
<Tabs.Screen
  name="newtab"
  options={{
    title: "New Tab",
    tabBarIcon: ({ color }) => (
      <IconSymbol size={28} name="icon.name" color={color} />
    ),
  }}
/>
```

3. **Add icon mapping** (if new icon): Update `components/ui/IconSymbol.tsx`

### Adding New Icons

1. **Choose SF Symbol name** from Apple's SF Symbols app
2. **Find Material Icon equivalent** at [icons.expo.fyi](https://icons.expo.fyi)
3. **Add mapping** in `components/ui/IconSymbol.tsx`:

```typescript
const MAPPING = {
  "sf.symbol.name": "material-icon-name",
  // ... existing mappings
};
```

### Creating Themed Components

```typescript
import { useThemeColor } from '@/hooks/useThemeColor';

type Props = {
  lightColor?: string;
  darkColor?: string;
  // ... other props
};

export function CustomComponent({ lightColor, darkColor, ...props }: Props) {
  const color = useThemeColor({ light: lightColor, dark: darkColor }, 'text');

  return (
    // Component using the resolved color
  );
}
```

### Customizing Theme Colors

Edit `constants/Colors.ts`:

```typescript
export const Colors = {
  light: {
    text: "#11181C",
    background: "#fff",
    tint: "#0a7ea4", // Primary app color
    // ... other colors
  },
  // ... dark theme
};
```

### Adding Global State/Context

Create context providers in `app/_layout.tsx` or create separate context files:

```tsx
// In _layout.tsx
<ThemeProvider value={colorScheme === "dark" ? DarkTheme : DefaultTheme}>
  <YourContextProvider>
    <Stack>{/* screens */}</Stack>
  </YourContextProvider>
</ThemeProvider>
```

### Adding External Links

Use `ExternalLink` component for links that should open in-app browser on native:

```tsx
import { ExternalLink } from "@/components/ExternalLink";

<ExternalLink href="https://docs.expo.dev">
  <ThemedText type="link">Learn more</ThemedText>
</ExternalLink>;
```

### Platform-Specific Code

Use platform checks or create separate files:

```typescript
import { Platform } from "react-native";

// Conditional code
if (Platform.OS === "ios") {
  // iOS-specific code
}

// Or separate files (automatic platform selection)
// Component.ios.tsx (iOS-specific)
// Component.android.tsx (Android-specific)
// Component.web.tsx (Web-specific)
// Component.tsx (fallback/default)
```

**Examples in codebase**:

- `IconSymbol.ios.tsx` - Uses SF Symbols
- `IconSymbol.tsx` - Uses Material Icons
- `useColorScheme.web.ts` - Web-specific color scheme detection

## Development Scripts

```bash
npm start              # Start Expo development server (Metro bundler)
npm run android        # Run on Android emulator/device
npm run ios           # Run on iOS simulator/device
npm run web           # Run on web browser (localhost)
npm run dev           # Start development server on port 3000
npm run lint          # Run ESLint with Expo configuration
npm run reset-project # Reset to blank project (moves current to app-example/)
```

### Development Server Options

When running `npm start`, you can press:

- `a` - Open on Android
- `i` - Open on iOS simulator
- `w` - Open in web browser
- `r` - Reload app
- `m` - Toggle menu
- `d` - Show developer menu
- `j` - Open debugger

## Dependencies Overview

### Core Framework

- `expo` (SDK 53) - Expo development platform with new architecture
- `expo-router` - File-based routing system built on React Navigation
- `react-native` (0.79.5) - React Native framework
- `react` (19.0.0) - React library

### Navigation & Routing

- `@react-navigation/native` - Navigation core
- `@react-navigation/bottom-tabs` - Bottom tab navigation
- `@react-navigation/elements` - Navigation UI elements
- `react-native-screens` - Native screen management
- `react-native-safe-area-context` - Safe area handling

### UI & Styling

- `expo-symbols` - iOS SF Symbols support
- `@expo/vector-icons` - Material Icons and other icon sets
- `expo-image` - Optimized image component
- `expo-blur` - Blur effects for iOS tab bar
- `react-native-reanimated` - Advanced animations
- `react-native-gesture-handler` - Gesture recognition

### Platform Integration

- `expo-haptics` - Haptic feedback
- `expo-web-browser` - In-app browser functionality
- `expo-linking` - Deep linking support
- `expo-status-bar` - Status bar customization
- `expo-system-ui` - System UI controls
- `expo-splash-screen` - Splash screen management

### Development Tools

- `typescript` - Type checking
- `eslint` with `eslint-config-expo` - Code linting
- `@types/react` - React TypeScript definitions

## Best Practices for AI Development

1. **Follow existing patterns** - Study existing components before creating new ones
2. **Use TypeScript interfaces** - Define clear prop types for all components
3. **Leverage the theming system** - Use `ThemedText`/`ThemedView` and `useThemeColor`
4. **Platform-appropriate icons** - Add SF Symbol → Material Icon mappings
5. **Test cross-platform** - Verify iOS, Android, and web compatibility
6. **Use path aliases** - Import with `@/` prefix (configured in tsconfig.json)
7. **Follow file-based routing** - Understand the `app/` directory structure
8. **Optimize images** - Use `expo-image` and provide multiple densities
9. **Handle external links properly** - Use `ExternalLink` component for external URLs
10. **Implement proper error boundaries** - Add `+not-found.tsx` for unmatched routes

### Component Development Guidelines

```typescript
// Good: Themed component with proper TypeScript
export type CustomComponentProps = {
  title: string;
  lightColor?: string;
  darkColor?: string;
  onPress?: () => void;
};

export function CustomComponent({
  title,
  lightColor,
  darkColor,
  onPress,
}: CustomComponentProps) {
  const textColor = useThemeColor(
    { light: lightColor, dark: darkColor },
    "text"
  );

  return (
    <ThemedView>
      <ThemedText style={{ color: textColor }}>{title}</ThemedText>
    </ThemedView>
  );
}
```

### Icon Development Pattern

```typescript
// 1. Choose SF Symbol name from Apple's SF Symbols app
// 2. Find equivalent at icons.expo.fyi
// 3. Add to mapping in components/ui/IconSymbol.tsx
const MAPPING = {
  "plus.circle.fill": "add-circle", // SF Symbol → Material Icon
};

// 4. Use in components
<IconSymbol name="plus.circle.fill" size={24} color={Colors.light.tint} />;
```

## File Naming Conventions

- **Screens**: PascalCase (e.g., `ProfileScreen.tsx`, `index.tsx`)
- **Components**: PascalCase (e.g., `ThemedButton.tsx`, `CustomModal.tsx`)
- **Hooks**: camelCase with 'use' prefix (e.g., `useApiData.ts`, `useLocalStorage.ts`)
- **Constants**: PascalCase (e.g., `Colors.ts`, `ApiConfig.ts`)
- **Types**: PascalCase with descriptive suffix (e.g., `UserTypes.ts`, `ApiTypes.ts`)
- **Platform files**: `.ios.tsx`, `.android.tsx`, `.web.tsx` suffixes
- **Utils**: camelCase (e.g., `formatDate.ts`, `apiHelpers.ts`)

### Import Path Conventions

```typescript
// Use @ alias for project imports (configured in tsconfig.json)
import { Colors } from "@/constants/Colors";
import { ThemedText } from "@/components/ThemedText";
import { useThemeColor } from "@/hooks/useThemeColor";

// Relative imports for local files
import { LocalComponent } from "./LocalComponent";
```

## Project Reset & Cleanup

The project includes a `reset-project.js` script that:

1. **Preserves example code** - Moves current implementation to `app-example/`
2. **Creates blank slate** - New minimal `app/` directory
3. **Maintains structure** - Keeps configuration and dependencies
4. **Safe operation** - Can be undone by moving files back

```bash
npm run reset-project  # Interactive script with prompts
```

This structure provides a solid foundation for scalable React Native development with modern Expo patterns and cross-platform considerations.

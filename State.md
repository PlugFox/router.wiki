## State
```json

{
  "routes": [
    {
      "name": "home",
      "arguments": {}
    },
    {
      "name": "tabs",
      "arguments": {}
    },
    {
      "name": "about",
      "arguments": {}
    }
  ]
}
```

## Routes
```dart
@sealed
abstract class Routes {
  Routes._();
  Page<void> custom(String name, Map<String, Object?> arguments);
  Page<void> home() => ScreenPage(‘home’);
  Page<void> tabs() => IndexedPage(‘tabs’);
  Page<void> about(String title) => DialogPage(‘about’, {‘title’: title});
}
```

# Page builder
```dart
Map<Route, PageBuilder> $routes = <Route, PageBuilder>{
  ‘home’: ScreenBuilder(
    (context, arguments) => HomeScreen(),
    transition: Default,
  ),
  ‘tabs’: IndexedBuilder(
    (context, current, child) => TabsScreen(current: current, child: child),
    transition: Material,
  ),
  ‘about’: DialogBuilder(
    (context, arguments) => AboutDialog(title: arguments[‘title’]! as String),
    transition: Cupertino,
  ),
}
```
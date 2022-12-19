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
  Page<void> home() => HomePage();
  Page<void> tabs() => TabsPage();
  Page<void> about(String title) => AboutPage(title: title});
}
```

## Page builder
```dart
Map<Type, PageBuilder> $routes = <Type, PageBuilder>{
  HomePage: ScreenBuilder(
    (context, arguments) => HomeScreen(),
    transition: Default,
  ),
  TabsPage: IndexedBuilder(
    (context, current, child) => TabsScreen(current: current, child: child),
    transition: Material,
  ),
  AboutPage: DialogBuilder(
    (context, arguments) => AboutDialog(title: arguments[‘title’]! as String),
    transition: Cupertino,
  ),
}
```
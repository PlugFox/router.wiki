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
<Route, PageBuilder>{
  home: ScreenBuilder(
    (context, arguments) => HomeScreen(),
  ),
  tabs: IndexedBuilder(
    (context, tabs, current, child) => TabsScreen(current: current, child: child),
  ),
  about: DialogBuilder(
    (context, arguments) => AboutDialog(title: arguments[‘title’]! as String),
  ),
}
```
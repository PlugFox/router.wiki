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
    (context, arguments) => …
  ),
  tabs: IndexedBuilder (
    tabs: [],
    (context, tab, child) => …
  ),
  about: DialogBuilder (
    (context, arguments) => …
  ),
}
```
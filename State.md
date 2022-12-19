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
      "arguments": {
        "current": "account",
        "stack": {
          "shop": [
            {
              "name": "shop",
              "arguments": {}
            },
            {
              "name": "category",
              "arguments": {
                "id": "electronics"
              }
            },
            {
              "name": "category",
              "arguments": {
                "id": "smartphones"
              }
            },
            {
              "name": "product",
              "arguments": {
                "id": 123,
                "title": "iPhone 10"
              }
            }
          ],
          "basket": [
            {
              "name": "basket",
              "arguments": {}
            },
            {
              "name": "checkout",
              "arguments": {}
            }
          ],
          "account": [
            {
              "name": "my_account",
              "arguments": {}
            },
            {
              "name": "orders",
              "arguments": {}
            }
          ]
        }
      }
    },
    {
      "name": "about",
      "arguments": {
        "title": "Example"
      }
    }
  ]
}
```

## Routes
```dart
@sealed
abstract class Routes {
  Routes._();
  RouteSettings<void> home() => HomeRoute();
  RouteSettings<void> tabs([String current]) => TabsRoute(current);
  RouteSettings<void> about(String title) => AboutRoute(title: title});
}
```

## Page builder
```dart
Map<Type, PageBuilder> $routes = <Type, PageBuilder>{
  HomeRoute: ScreenBuilder(
    (context, arguments) => HomeScreen(),
    transition: Default,
  ),
  TabsRoute: IndexedBuilder(
    (context, current, child) => TabsScreen(current: current, child: child),
    transition: Material,
  ),
  AboutRoute: DialogBuilder(
    (context, arguments) => AboutDialog(title: arguments[‘title’]! as String),
    transition: Cupertino,
  ),
}
```
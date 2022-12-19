## State
```json
{
  "routes": [
    {
      "name": "home",
      "arguments": null
    },
    {
      "name": "tabs",
      "arguments": {
        "current": "account",
        "stack": {
          "shop": [
            {
              "name": "shop",
              "arguments": null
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
              "arguments": null
            },
            {
              "name": "checkout",
              "arguments": null
            }
          ],
          "account": [
            {
              "name": "my_account",
              "arguments": null
            },
            {
              "name": "orders",
              "arguments": null
            }
          ]
        }
      }
    },
    {
      "name": "settings",
      "arguments": null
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
  RouteSettings home() => HomeRoute();
  RouteSettings tabs([String current]) => TabsRoute(current);
  RouteSettings settings(String title) => SettingsRoute(title: title});
  RouteSettings about(String title) => AboutRoute(title: title});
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
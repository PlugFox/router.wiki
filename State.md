## Serialization

`state` - inner state representation with protobufs  
`location` - active route path from `state`  

## State as json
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
sealed class Routes {
  static const HomeRoute home = HomeRoute(); // RouteSettings call();
  static const TabsRoute tabs = TabsRoute(); // RouteSettings call([String current])
  static const SettingsRoute settings = SettingsRoute(); // RouteSettings call()
  static const AboutRoute about = AboutRoute(); // RouteSettings call({required String title})
  static const ProductRoute about = ProductRoute(); // RouteSettings call({required int id, required String title})

  static Map<Route, PageBuilder> get $routes => …
}
```

or 

```dart
enum Routes implements OctopusRoute {
  home(HomeRoute()),
  tabs(TabsRoute()),
  settings(SettingsRoute()),
  about(AboutRoute()),
  product(ProductRoute());

  const Routes(this._route);

  final Route _route;

  @override
  String get name => _route.name;
}
```


## Page builder
```dart
Map<Route, PageBuilder> $routes = <Type, PageBuilder>{
  Routes.home: ScreenBuilder(
    (context, arguments) => HomeScreen(),
    transition: Default,
  ),
  Routes.tabs: IndexedBuilder(
    (context, current, child) => TabsScreen(current: current, child: child),
    transition: Material,
  ),
  Routes.settings: DialogBuilder(
    (context, arguments) => AboutDialog(title: arguments[‘title’]! as String),
    transition: Cupertino,
  ),
  Routes.product: ScreenBuilder(
    (context, arguments) => ProductScreen(id: arguments[‘id’]! as int, title: arguments[‘title’]! as String),
    transition: Default,
  ),
}
```

## State mutation
```dart
// Add new route on top of current navigation
// state.push<T extends Navigation>(
//   Route,
//   [NavigationRoute<T> nestedNavigator = const RootNavigator()]
// );
// e.g. Add to top route
state.push(Routes.settings());
// e.g. Add to active nested navigation stack if exist
state.push(Routes.product(id: 123, title: “iPhone”), Routes.tabs)

// Pop from active navigation stack
// e.g. pop
state.pop();

// Mutate state
// state.change<T extends Navigation>(
//   NestedState<T> Function(MNestedState<T>) mutation,
//   [NavigationRoute<T> nestedNavigator = const RootNavigator()]
// );
// e.g. mutate root state
state.change((MutableRootState state) => state..routes=[…]);
// e.g. mutate nested navigators state (resolved through type inference)
state.change((MutableIndexedState state) => state..current=…, Routes.tabs);
```

## State attributes
```dart
СhangeableRoute (Change, Push, Pop), MutableRoute, IndexedRoute, RootRoot, NavigationStackRoute
```

## Router controller attributes
```dart
СhangeableRoute (Change, Push, Pop) - shortcats to root state
```

## Examples
```dart
Router.of(context).push(…)
Router.of(context).change((state) => …)
Router.of(context).push(…, Routes.name)
Router.of(context).change((state) => …, Routes.name)
Router.of(context).navigate(‘/a/b/c’)
Router.of(context).pop()
Router.of(context).state
```
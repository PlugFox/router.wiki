Different encoders: zlib, base64, json, url

```dart
/// Converts between [String] and [RouteState].
@internal
class RouteInformationParserImpl<T extends RouteState> implements RouteInformationParser<T> {
  /// Creates a [RouteInformationParserImpl].
  RouteInformationParserImpl();

  @override
  Future<T> parseRouteInformationWithDependencies(
    RouteInformation routeInformation,
    BuildContext context,
  ) =>
      parseRouteInformation(routeInformation);

  @override
  Future<T> parseRouteInformation(RouteInformation routeInformation) =>
      SynchronousFuture<T>(RouteState.fromLocation(routeInformation.location));

  @override
  RouteInformation restoreRouteInformation(T state) =>
      RouteInformation(location: state.location);
}
```
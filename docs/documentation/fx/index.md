# FX

JavaFX views whose FXML controllers are CDI beans, loaded through FxWeaver.

| | |
|---|---|
| **Documentation** | [fludakit.github.io/fx](https://fludakit.github.io/fx/) |
| **Source** | [github.com/fludakit/fx](https://github.com/fludakit/fx) |
| **Artifacts** | `fluda-fx-core`, `fluda-fx-cdi` |

The reference documentation for this module lives in the module repository and is published with GitHub Pages.

Declare `io.github.fludakit.fx.cdi.CdiApplication` as the Maven main class. Keep a CDI SE implementation such as Weld SE on the classpath, and keep `META-INF/beans.xml` in the application archive. Name the view in a `@StageReady` observer with `fxWeaver.loadView(...)`. `CdiApplication` starts the container, fires the primary stage, shows the stage once a scene is set, and closes the container in `stop`.

## FxmlView

Put `@FxmlView` on the controller class. `loadView(HelloController.class)` builds the FXML resource name from that annotation, then loads the name with `Class.getResource` on the controller class.

When `@FxmlView` has no value, or an empty value, the name is the simple class name plus `.fxml`. `loadView` uses that same name when the class has no `@FxmlView`. A relative value is resolved from the controller package. A value that starts with `/` is resolved from the classpath root.

| Annotation | Resource loaded for `com.example.HelloController` |
|---|---|
| `@FxmlView` | `/com/example/HelloController.fxml` |
| `@FxmlView("hello.fxml")` | `/com/example/hello.fxml` |
| `@FxmlView("views/hello.fxml")` | `/com/example/views/hello.fxml` |
| `@FxmlView("/views/hello.fxml")` | `/views/hello.fxml` |

The [FXML views](https://fludakit.github.io/fx/fxml-view/) page has the same location rules with a CDI controller.

`CdiApplication` remains the recommended Maven main class. A custom `Application` can supply its own entry class. That class launches JavaFX from `main`, starts Weld in `init` with `new Weld()` and `weld.initialize()`, fires the primary stage with `StageReady` in `start`, shows the stage when a scene is set, and calls `weld.shutdown()` in `stop`. The [getting started guide](https://fludakit.github.io/fx/getting-started/) has the lifecycle and a sample class.

## Quick example

```xml
<mainClass>io.github.fludakit.fx.cdi.CdiApplication</mainClass>
```

```java
@Dependent
@FxmlView
public class HelloController {
}

public void onReady(@Observes @StageReady Stage stage) {
    stage.setScene(new Scene(fxWeaver.loadView(HelloController.class), 420, 240));
}
```

## Sections

- [Getting Started](https://fludakit.github.io/fx/getting-started/) — add the dependency, declare `CdiApplication` or a custom `Application`, and name the view from a `@StageReady` observer.
- [FXML Views](https://fludakit.github.io/fx/fxml-view/) — `@FxmlView`, how the FXML location is resolved, and loading the view with a CDI controller.

# FX

JavaFX views whose FXML controllers are CDI beans, loaded through FxWeaver.

| | |
|---|---|
| **Documentation** | [fludakit.github.io/fx](https://fludakit.github.io/fx/) |
| **Source** | [github.com/fludakit/fx](https://github.com/fludakit/fx) |
| **Artifacts** | `fluda-fx-core`, `fluda-fx-cdi` |

The reference documentation for this module lives in the module repository and is published with GitHub Pages.

Declare `io.github.fludakit.fx.cdi.CdiApplication` as the Maven main class. Keep a CDI SE implementation such as Weld SE on the classpath, and keep `META-INF/beans.xml` in the application archive. Name the view in a `@StageReady` observer with `fxWeaver.loadView(...)`. `CdiApplication` starts the container, fires the primary stage, shows the stage once a scene is set, and closes the container in `stop`.

A custom `Application` can replace `CdiApplication`. That class launches JavaFX from `main`, starts the CDI SE container in `init`, fires the primary stage with `StageReady` in `start`, shows the stage when a scene is set, and closes the container in `stop`. The [getting started guide](https://fludakit.github.io/fx/getting-started/) has the lifecycle and a sample class.

## Quick example

```xml
<mainClass>io.github.fludakit.fx.cdi.CdiApplication</mainClass>
```

```java
public void onReady(@Observes @StageReady Stage stage) {
    stage.setScene(new Scene(fxWeaver.loadView(HelloController.class), 420, 240));
}
```

## Sections

- [Getting Started](https://fludakit.github.io/fx/getting-started/) — add the dependency, declare `CdiApplication` or a custom `Application`, and name the view from a `@StageReady` observer.

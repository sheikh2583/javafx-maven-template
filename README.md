# JavaFX Maven starter template

A minimal JavaFX 17 project that builds and runs with one Maven command. Use it as the starting point for a desktop app without configuring JavaFX by hand.

## What's included

- Java 17 and JavaFX 17.0.15 (`javafx-controls` and `javafx-fxml`)
- `javafx-maven-plugin`, so `mvn javafx:run` launches the app
- A sample `App.java` window and a JUnit test
- Standard Maven layout that imports directly into Eclipse, IntelliJ IDEA and VS Code

## Quick start

You need JDK 17 or newer and Maven 3.6 or newer.

```sh
git clone https://github.com/sheikh2583/javafx-maven-template.git
cd javafx-maven-template
mvn javafx:run
```

To start your own project, choose **Use this template** at the top of the GitHub page and clone the new repository instead.

The JavaFX dependencies use the Windows classifier. On macOS or Linux, change `<classifier>win</classifier>` in `pom.xml` to `mac`, `mac-aarch64` or `linux`.

## Make it yours

1. In `pom.xml`, set `groupId`, `artifactId`, `name` and `version`.
2. Move `App.java` to your package and update its `package` line.
3. Point the plugin at the new class:

   ```xml
   <mainClass>com.example.myapp.App</mainClass>
   ```

## Run from an IDE

**Eclipse:** choose File → Import → Existing Maven Projects and select the folder. Then use Run As → Maven build with the goal `javafx:run`.

**IntelliJ IDEA or VS Code:** open the folder, let Maven import the project, and run the `javafx:run` goal from the Maven panel.

## Layout

```text
pom.xml                                        dependencies and plugins
src/main/java/com/example/javafxdemo/App.java  application entry point
src/test/java/com/example/javafxdemo/          tests
```

## Licence

[MIT](LICENSE)

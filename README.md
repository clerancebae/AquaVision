# AquaVision (Java prototype, no longer developed)

This repository holds an early student prototype of AquaVision: a desktop Java Swing game played with red/cyan (anaglyph) glasses, in which each eye sees its own layer of the screen. It began as a university course project.

**This prototype is no longer developed.** The current AquaVision project, a vision-training app for children, lives here: **https://clerancebae.github.io/aquavision/**

## Important

- Not a medical device. It does not diagnose, treat or cure any condition.
- Not tested in any clinical study, and no clinicians were involved in its development.
- Do not use it in place of your eye doctor's advice.

## Running it (for developers)

Requirements: JDK 21+ and the [SQLite JDBC driver](https://github.com/xerial/sqlite-jdbc) (e.g. `sqlite-jdbc-3.44.1.0.jar`).

```sh
# compile the sources under src/ with the JDBC jar on the classpath, then:
java -cp .:sqlite-jdbc-3.44.1.0.jar:resources Main      # macOS / Linux
java -cp .;sqlite-jdbc-3.44.1.0.jar;resources Main      # Windows
```

## License

MIT, see [LICENSE](LICENSE).

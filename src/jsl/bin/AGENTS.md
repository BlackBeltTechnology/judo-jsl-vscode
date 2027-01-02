# AGENTS.md — `src/jsl/bin`

Launch scripts that start the JSL language server (`ServerLauncher`) from the bundled `lib` jar.

| File | Purpose |
| --- | --- |
| `jsl-standalone` | POSIX start script, generated from a Gradle template according to its header. Resolves `APP_HOME`, picks `JAVA_HOME` or `java`, sets `CLASSPATH` to `lib/hu.blackbelt.judo.meta.jsl.server.embedded-ls.jar`, and `exec`s `org.eclipse.xtext.ide.server.ServerLauncher`. |
| `jsl-standalone.bat` | Windows twin of `jsl-standalone`: checks `JAVA_HOME` and `java.exe`, sets `CLASSPATH` under `%APP_HOME%\lib`, and runs `ServerLauncher` with `%*`. `JSL_STANDALONE_EXIT_CONSOLE` makes the failure exit code come from the script. |

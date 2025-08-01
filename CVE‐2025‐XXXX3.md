**Issue affecting**: BC-FJA 2.1.0

**Fixed versions**: BC-FJA 2.1.1

**Platform affected**: All JVMs.

In multi-JVM environments BC-FJA 2.1.0 could be found to create many library directories for the .so files required for native support. This could lead to server fragility, particularly in the case where it was difficult to identify which library directories were in use and which were not, with the subsequent strain on resources leading to service failure.

**Work around**: Strictly limit the number of JVMs providing services based on BC-FJA 2.1.0 so that effective monitoring and cleanup is possible on the server involved.
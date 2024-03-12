# Jar
To build a jar file, inside the build directory where all the classes are:
```bash
jar cfe <jar_name>.jar <name_of_main_class> *.class
```

Example:
```bash
jar cfe jar.jar Main *.class
```

# GraalVM
To compile the jar file to a native executable via GraalVM,
```bash
native-image -jar <jar_name>.jar
```
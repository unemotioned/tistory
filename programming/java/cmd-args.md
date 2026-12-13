# Command line arguments

How to pass arguments to a Java program from command line.

## Table of contents

- [Main method parameter](#main-method-parameter)
- [Javac](#javac)
- [Maven](#maven)
- [JAR](#jar)
- [Plugins](#plugins)

---

## Main method parameter

```java
public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < args.length; i++) {
            System.out.println("args " + i + ": " + args[i]);
        }
    }
}
```

- Main method takes **String array** as an argument.

<p align="center">
  <img src="../../assets/always-have-been.png" alt="always-have-been.png" height="256"/>
</p>

> [!NOTE]
> Unlike **C**, it does not require `int argc` parameter.

---

## Javac

More about javac from [java/javac.md](./javac.md)

Compile:

```sh
javac Main.java
```

- Creates `Main.class` file.

Run it with arguments:

```sh
java Main foo bar 123
```

Output:

```text
args 0: foo
args 1: bar
args 2: 123
```

> [!NOTE]
> Unlike **C**, 1st argument is not the program's path.

---

## Maven

Run with
[MvnRepository – exec-maven-plugin](https://mvnrepository.com/artifact/org.codehaus.mojo/exec-maven-plugin):

```sh
mvn compile

mvn exec:java -Dexec.args="foo bar 123"
```

- `-D`: Defines a maven property.

> [!IMPORTANT]
> Path to main class must be specified in `pom.xml`.

---

## JAR

After building JAR:

```sh
mvn package

java -jar target/my-app-1.0.jar foo bar 123
```

- `package` command will output **JAR** file under `target` directory.

---

## Plugins

Java libraries for parsing command line arguments.

- [MvnRepository – Apache Commons](https://mvnrepository.com/artifact/net.sourceforge.argparse4j/argparse4j)
- [MvnRepository – Argparse4j](https://mvnrepository.com/artifact/net.sourceforge.argparse4j/argparse4j)
- [MvnRepository – Args4j](https://mvnrepository.com/artifact/args4j/args4j)
- [MvnRepository – JCommander](https://mvnrepository.com/artifact/org.jcommander/jcommander)
- [MvnRepository – Picocli](https://mvnrepository.com/artifact/info.picocli/picocli)

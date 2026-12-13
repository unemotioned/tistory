# File

```java
import java.io.File;
```

## Table of contents

- [Check existence](#check-existence)
- [Create file](#create-file)
- [Create directory](#create-directory)
  - [Parent directories](#parent-directories)

---

## Check existence

```java
public void checkFile(String fileName) {
  File file = new File(fileName);

  if (file.isFile()) {
    System.out.println(file + " is a file");
  } else if (file.isDirectory()) {
    System.out.println(file + " is a directory");
  } else if (!file.exists()) {
    System.out.println(file + " doesn't exists");
  }
}
```

---

## Create file

```java
public void createFile(String fileName) {
  File file = new File(fileName);

  try {
    if (file.createNewFile()) {
      System.out.println(fileName + " is created");
    }
  } catch (IOException e) {
    System.out.println(e);
  }
}
```

---

## Create directory

```java
public void makeDirectory(String dir) {
  File dir = new File(dir);

  if (dir.mkdir()) {
    System.out.println(dir + " created");
  }
}
```

### Parent directories

create missing parent directories too

```java
public void makeDirectories() {
  String dir = "foo/bar/bazz";
  File dir = new File(dir);

  if (dir.mkdirs()) {
    System.out.println(dir + " created");
  }
}
```

> [!NOTE]
> `try - catch` not necessary.

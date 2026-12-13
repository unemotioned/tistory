# PowerShell

Windows powershell commands. Which is different from `CMD`.

## Table of contents

- [Get child](#get-child)
- [Set location](#set-location)
- [Create file or folder](#create-file-or-folder)
- [Rename file or folder](#rename-file-or-folder)
- [Move file or folder](#move-file-or-folder)
- [Delete file or folder](#delete-file-or-folder)
- [Copy file or folder](#copy-file-or-folder)

---

## Get child

List folders and files inside current path.

```ps1
Get-ChildItem

dir # alias
ls # unix alias
```

---

## Set location

Move into other folder.

```ps1
Set-Location "C:\there" # absolute path

# unix alias
cd "what\is\there"

cd ..     # move to parent folder
cd ../..  # move to parent's parent
cd ../foo # go to folder next to current folder

pwd # print working directory
```

---

## Create file or folder

Create new folder or file.

- **Folder**

```ps1
New-Item -ItemType Directory -Path "new-folder"

# alias
mkdir new-folder
```

- **File**

```ps1
New-Item -ItemType File -Path "new-file.txt"

# alias
ni new-file.txt
```

> [!IMPORTANT]
> Argument for `-ItemType` option if different.

---

## Rename file or folder

```ps1
Rename-Item "before" "after"

# alias
ren "before" "after"

# same for file
ren "before.txt" "after.txt"
```

> [!NOTE]
> No `-Recurse` flag needed when renaming folder.

---

## Move file or folder

Relocate folder or file to another path.

```ps1
Move-Item "original-path" "new-path"

# alias
mv "original-path" "new-path"
```

---

## Delete file or folder

- **Folder**
  - `-Recurse`: for none-empty folder
  - `-Force`: hidden/read-only files

```ps1
Remove-Item "C:\path\to\folder" -Recurse -Force

# alias
rm "C:\path\to\folder" -Recurse -Force
```

- **File**

```ps1
rm "file-name.txt"

rm "file-name.txt" -Force # if hidden/read-only
```

---

## Copy file or folder

```ps1
Copy-Item "C:\source\folder" "C:\destination" -Recurse

# alias
cp "C:\source\folder" "C:\destination" -Recurse
```

Copy file without `-Recurse` flag.

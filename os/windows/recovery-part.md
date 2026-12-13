# Recovery partition

How to remove and recover the `recovery partition`.

## See also

- [YouTube – Fix "Can't Extend C Drive with Unallocated Space" in Windows 10/11 - Techy Druid](https://www.youtube.com/watch?v=K76z0gQm9oA)
- [windows/diskpart.md](./diskpart.md)

## Table of contents

- [Prepare disk](#prepare-disk)
- [Delete](#delete)
- [Recover](#recover)

---

## Prepare disk

Open `cmd` with admin privilege:

```ps1
reagentc /disable

diskpart

list disk

# disk with windows installed
sel disk 0

list part

# select the recovery partition
sel part 4

detail part
```

Copy the value of `Type` and `Attrib`.

---

## Delete

> [!WARNING]
> `reagentc` must be disabled before deleting recovery partition.

```ps1
del part override
```

Now you can expand the empty space next to the `C:` partition.

---

## Recover

Create a 1GB partition.

> [!TIP]
> Do not assign a letter to keep it invisible from file explorer.

From `diskpart`, select the created partition.

Then assign previously used `ID` and `Attributes` values:

```ps1
set id={copied-id-value}

gpt attributes={copied-attirb-value}

exit

reagentc /enable
```

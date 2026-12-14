# Diskpart

Windows filesystem management command-line utility.

## See also

- [windows/recovery-part.md](./recovery-part.md)

## Table of contents

- [Basic commands](#basic-commands)
- [Shrink](#shrink)
- [Extend](#extend)
- [Delete partition](#delete-partition)
- [Clean disk](#clean-disk)
- [New partition](#new-partition)
- [Format partition](#format-partition)
  - [Remove letter](#remove-letter)

---

## Basic commands

> [!NOTE]
> Open `cmd` with admin privilege to use `diskpart`.

```ps1
diskpart

list disk
select disk 0
detail disk

list partition
select partition 1
detail partition

list volume
select volume 2
detail volume

exit
```

- Abbreviations
  - `select` &rarr; `sel`
  - `delete` &rarr; `del`
  - `partition` &rarr; `part`
  - `volume` &rarr; `vol`

---

## Shrink

Select partition first.

Maximum available shrink space in MB:

```ps1
shrink querymax
```

- Windows may not be able to shrink beyond unmovable files

Shrink specified amount:

```ps1
shrink desired=262144
```

- 256 \* 1024 = 262144 MB

---

## Extend

Select partition at immediate left of unallocated space.

Use all remaining unallocated space:

```ps1
extend
```

extend specify amount:

```ps1
extend size=524288
```

- 512 \* 1024 = 524288 MB

---

## Delete partition

> [!WARNING]
> `delete` command will delete every data from the partition.

```ps1
select partition 3

delete partition
```

Override to delete protected partition (e.g EFI):

```ps1
delete partition override
```

---

## Clean disk

> [!WARNING]
> `clean` command will delete every data from the disk.

Remove every partitions from the disk.

```ps1
select disk 4

clean
```

Clean and write 0:

```ps1
clean all
```

---

## New partition

Select disk containing unallocated space.

Use all remaining unallocated space:

```ps1
create partition primary
```

Specify size:

```ps1
create partition primary size=262144
```

---

## Format partition

After creating new partition.

```ps1
format fs=exfat quick label="Local Disk"

assign letter=E
```

| Filesystem | Full name                  | Description                                                                        | DiskPart command  |
| ---------- | -------------------------- | ---------------------------------------------------------------------------------- | ----------------- |
| **FAT32**  | File Allocation Table 32   | Legacy filesystem with broad compatibility. Maximum single file size: (4GB - 1B).  | `format fs=fat32` |
| **exFAT**  | Extended FAT               | Designed for flash drives and external storage. Good cross-platform compatibility. | `format fs=exfat` |
| **NTFS**   | New Technology File System | Default modern Windows filesystem. Supports permissions.                           | `format fs=ntfs`  |

- `quick`: perform quick format
- Non-`quick`: perform full format

### Remove letter

Makes the volume invisible from file explorer.

```ps1
select volume 6

remove letter=E
```

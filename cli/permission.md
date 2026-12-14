# Permission

> "The numbers, Mason! What do they mean. Where are they broadcast from?"[^1]

```sh
sudo chmod 644 /usr/share/keyrings/wezterm-fury.gpg
```

---

## Numeric values

| Permission | Value |
| ---------- | ----- |
| Read       | 4     |
| Write      | 2     |
| Execute    | 1     |

> [!NOTE]
> `0`: No permission at all.

---

## Digit positions

| Digit | Applies to |
| ----- | ---------- |
| 1st   | Owner      |
| 2nd   | Group      |
| 3rd   | Others     |

- `6`: 4(read) + 2(write) = owner can **read and write**.
- `4`: group can only **read**.
- `4`: others can only **read**.

---

## Check privileges

Do `ls -l` to see permission for each file:

```sh
-rw-r--r--
```

`744` is also common.

```sh
-rwx-rw-rw-
```

### File type

The very first character indicates the file type.

- `-`: regular file
- `d`: directory
- `l`: symbolic link
- `c`: character device - **stream** transfers data one character/byte at a time
- `b`: block device - **storage device**
- `s`: socket - communication between processes
- `p`: named pipe (FIFO) - methods for processes to send data to each other

[^1]: Reference to **Grigori Weaver** from _Call of Duty: Black Ops_.

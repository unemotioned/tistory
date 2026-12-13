# SCP

Move file / directory between local and SSH machine.

---

## Copy file

From local to remote machine.

```sh
scp ~/myfolder/filename user@ip_addr:/path/to/destination/filename
```

Or change file name as you copy.

```sh
scp ~/myfolder/myfile user@ip_addr:/path/to/destination/filename
```

---

## Copy directory

Copy directory with the `recursive` flag.

```sh
scp -r ~/myfolder user@ip_addr:/path/to/destination/
```

---

## Copy from remote

Just flip the source and destination.

```sh
scp -r user@ip_addr:/path/to/destination/ ~/myfolder
```

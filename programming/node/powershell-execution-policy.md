# PowerShell execution policy

Fix the `npm` command not working on **Windows PowerShell**.

---

## Check current policy

Open `PowerShell` or `cmd` with **Admin Privilege**.

```sh
Get-ExecutionPolicy
```

Output would be `Restricted`.

## Allow for current user

```sh
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Enter `Y`.

## Check functionality

Now `npm` commands should work.

```sh
npm --version
```

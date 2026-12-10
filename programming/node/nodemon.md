# Nodemon

Monitor changes in source code and automatically restarts your program.

## Also see

- [nodemon.io](https://nodemon.io/)

---

## Installation

```sh
npm i -g nodemon

nodemon -v
```

---

## Configuration

Inside `nodemon.json`:

```json
{
  "watch": ["chap08"],
  "ext": "py",
  "ignore": [],
  "exec": "python3 ./chap08/binary_tree.py",
  "events": {
    "start": "clear"
  }
}
```

- `watch`: Files or directories to monitor.
- `ext`: File extensions to watch.
- `ignore`: Path to exclude.
- `exec`: Command to run on changes.
- `start`: Command to run on start before `exec`.

> [!NOTE]
> On Windows use `cls` instead of `clear` for `events.start`.

---

## Usage

```sh
nodemon
```

Enter `rs` to restart.

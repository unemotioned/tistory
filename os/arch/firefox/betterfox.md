# Betterfox

`about:config` tweaks to enhance _Firefox_ without using third-party codes.

## References

- [Betterfox](https://github.com/yokoffing/Betterfox)
- [tony](https://www.youtube.com/watch?v=w2WhisIOxiE&t=377s)

---

## 1. Download user.js

Download `user.js` from the repository.

```sh
wget https://github.com/yokoffing/Betterfox/blob/main/user.js
```

---

## 2. Get profile directory

From firefox url open:

```text
about:support
```

Copy path of `Profile Directory`.

---

## 3. Move user.js to profile directory

Move downloaded `user.js` file to profile directory:

```sh
mv Downloads/user.js /home/unemotioned/.config/mozilla/firefox/es2l9sx6.default-release/user.js
```

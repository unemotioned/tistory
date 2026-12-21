# Curl

Transfer data from or to server using URLs.

## See also

- [Curl Man Page](https://curl.se/docs/manpage.html)

## Table of contents

- [Usage](#usage)
  - [Resume download](#resume-download)
  - [Run remote script](#run-remote-script)
  - [Print to stdout](#print-to-stdout)
- [Send data](#send-data)

---

## Usage

```sh
curl -fsSL <URL> -o <file>
```

- `-f (--fail)`: return error if HTTP response is 400 or higher (ex: 404, 500)

- `-s (--silent)`: hide progress meter and error message

- `-S (--show-error)`: show error message if used with `-s`
  - `-sS`: hides progress meter while showing error message

- `-L (--location)`: follow HTTP redirection to final URL

- `-o (--output)`: write output to given file instead of stdout

### Resume download

```sh
curl -C - -O <URL>
```

- `-C - (--continue-at -)`: resume interrupted download if supported
  - `-`: check already existing file size to presume where to resume the
    download

- `-O (--remote-name)`: download using same name as remote

### Run remote script

> [!NOTE]
> Not a safe method.

```sh
curl -fsSL <URL>/install.sh | sh
```

- `| sh`: pipe data to `sh` to run stdin as shell script

### Print to stdout

Print content of file on terminal as stdout:

```sh
curl <URL>
```

---

## Send data

```sh
curl -X post -d "name=foobar&age=19" https://example.com
```

Update or replace:

```sh
curl -X put -d "name=foobar&age=19" https://example.com/users/1
```

- `-d (--data)`: send data as HTTP POST request by default if method is not
  specified

- `-X (--request)`: specify the HTTP method
  - `get`: retrieve data (default without `-d`)
  - `post`: submit data to server
  - `put`: create / replace resource at URL
  - `delete`: delete specific resource

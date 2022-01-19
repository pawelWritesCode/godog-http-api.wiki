## Set-up:

### First time:

##### Clone repository

```
git clone https://github.com/pawelWritesCode/godog-example-setup.git
```
Note, that cloned repository **should not be inside GOPATH** (type `go env` to see value of `GOPATH`)!

##### Download go packages & godog CLI

```shell
make download-dependencies
```

Afterwards, `godog` CLI (represented as binary file) will be downloaded to `$GOPATH/bin` directory. This directory should be added to
your [$PATH](https://en.wikipedia.org/wiki/PATH_(variable))! 
You can check whether `godog` CLI is globally available by:

```shell
godog --version
```

##### Create .env file

```shell
make env
```

This file contains godog environment variables. Adjust it to your needs.

##### ✂ Remove unnecessary files and directories

**Warning**: This command removes `.git/`, `.github/`, `bin/`, `assets/`, `.gitignore` and example test suite from `features/` dir. If you want 
to keep any of these (for example if you want to use `features/users_crud.feature` as example for your test suites),
then **do not run this command!**
```shell
make clean
```

![usage gif 1](https://github.com/pawelWritesCode/godog-example-setup/blob/main/assets/gifs/usage_1.gif)

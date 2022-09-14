## Project structure:
```text
.
├── LICENSE
├── Makefile                        - source of useful commands (make env, make download-dependencies, make clean)
├── README.MD
├── assets                          - temporary directory with repository assets
│   ├── gifs
│   ├── png
│   ├── svg
│   └── test_server                 - binaries with simple CRUD API server, required ONLY for testing purposes
│       ├── bin
│       └── doc
├── defs                            - 🥒 package with implementation of godog methods(steps)
│   └── scenario.go                 - 🥒 here add your custom methods(steps) definitions if required
├── features                        - 🥒 place for your tests (files with .feature extension)
│   ├── 7timer
│   ├── helium
│   ├── httpbin
│   └── test_server
├── go.mod
├── go.sum
└── main_test.go                    - 🥒 setup of godog framework

```
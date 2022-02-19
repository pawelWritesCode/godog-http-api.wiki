## Project structure:
```text
.
├── LICENSE
├── Makefile                        - source of useful commands (make env, make download-dependencies, make clean)
├── README.MD
├── assets                          - temporary directory with repository assets
│   ├── gifs
│   │   ├── usage_0.gif
│   │   ├── usage_1.gif
│   │   └── usage_2.gif
│   └── test_server                 - binaries with simple CRUD API server, required ONLY for testing purposes
│       ├── bin
│       └── doc
├── defs                            - 🥒 package with implementation of godog methods(steps)
│   └── scenario.go                 - 🥒 here add your custom methods(steps) definitions if required
├── features                        - 🥒 place for your tests (files with extension .feature)
│   └── test_server
│       ├── create.feature
│       ├── delete.feature
│       ├── get_many.feature
│       ├── get_one.feature
│       └── replace.feature
├── go.mod
├── go.sum
└── main_test.go                    - 🥒 setup for godog framework

```
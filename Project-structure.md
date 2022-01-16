## Project structure:
```
.
├── LICENSE
├── Makefile                        - source of useful commands (make env, make download-dependencies, make clean)
├── README.MD
├── assets                          - temporary folder with project assets
│   ├── gifs                  
│   └── test_server                 - binaries with simple CRUD API server, required ONLY for testing purposes
├── defs                            - 🥒 package with implementation of godog methods(steps)
│   └── scenario.go                 - 🥒 here add your custom methods(steps) definitions if required
├── features                        - 🥒 place for your tests (files with extensions .feature)
│   └── users_crud.feature          - 🥒 simple test feature, required ONLY for testing purposes
├── go.mod
├── go.sum
└── main_test.go                    - 🥒 setup for godog framework

```
# Requirements

- Java (1.6 or greater)
- Leiningen (2.0 or greater)
- Unix environment\*

\* Clojure works on any environments supported by Java. But this guide supposes Unix OS such as Linux and Mac OS.

## Java

Install Java from [Oracle website](https://www.oracle.com/java/index.html).

## Leiningen

[Leiningen](http://leiningen.org/) is a popular build tool for Clojure.

Install Leiningen according to [the official instruction](http://leiningen.org/#install).

# Getting started

## Creating project

First, create a new Leiningen project with `lein new` command.

```bash
$ lein new cljam-start
$ cd cljam-start
```

This command creates `cljam-start/` directory and generates the project files in the directory.

```
cljam-start/
├── CHANGELOG.md
├── LICENSE
├── README.md
├── doc/
│   └── intro.md
├── project.clj
├── resources/
├── src/
│   └── cljam_start/
│       └── core.clj
└── test/
    └── cljam_start/
        └── core_test.clj
```

## Configuration

Then add `cljam` dependency to the project configuration in `project.clj`.

```clojure
(defproject cljam-start "0.1.0-SNAPSHOT"
  :description "FIXME: write description"
  :url "http://example.com/FIXME"
  :license {:name "Eclipse Public License"
            :url "http://www.eclipse.org/legal/epl-v10.html"}
  :dependencies [[org.clojure/clojure "1.8.0"]
                 [cljam "0.1.4"]) ; <- Add this line
```

Under construction...
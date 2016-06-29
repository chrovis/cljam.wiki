- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Command-line interface](#command-line-interface)

# Requirements

- Java (1.7 or greater)
- Leiningen (2.0 or greater)
- Unix environment\*

\* Clojure works on any environments supported by Java. But this guide supposes Unix OS such as Linux and Mac OS.

## Java

Install Java from [Oracle website](https://www.oracle.com/java/index.html), [OpenJDK website](http://openjdk.java.net/), or package manager.

## Leiningen

[Leiningen](http://leiningen.org/) is a popular build tool for Clojure.

Leiningen is similar to Maven and Gradle. It automatically resolves dependent libraries and classpath according to the project configuration. You do not have to install Clojure itself.

Install Leiningen according to [the official instruction](http://leiningen.org/#install).

# Getting started

## Creating project

First, create a new Leiningen project with `lein new` command.

```console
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


Leiningen automatically downloads Clojure, cljam, and other dependent libraries. Execute `lein deps`.

```console
$ lein deps
Retrieving org/clojure/clojure/1.8.0/clojure-1.8.0.pom from central
Retrieving org/sonatype/oss/oss-parent/7/oss-parent-7.pom from central
Retrieving cljam/cljam/0.1.4/cljam-0.1.4.pom from clojars
  ...
Retrieving org/clojure/tools.logging/0.3.1/tools.logging-0.3.1.jar from central
Retrieving org/clojure/clojure/1.8.0/clojure-1.8.0.jar from central
Retrieving org/clojure/tools.cli/0.3.3/tools.cli-0.3.3.jar from central
  ...
Retrieving pandect/pandect/0.5.4/pandect-0.5.4.jar from clojars
Retrieving cljam/cljam/0.1.4/cljam-0.1.4.jar from clojars
Retrieving potemkin/potemkin/0.4.1/potemkin-0.4.1.jar from clojars
  ...
```

## Preparing resources

Downloads example SAM/BAM files (`test.sam` and `test.bam`) into `resources/` directory.

```console
$ wget https://raw.githubusercontent.com/chrovis/cljam/master/test-resources/test.sam -O resources/test.sam
$ wget https://raw.githubusercontent.com/chrovis/cljam/master/test-resources/test.bam -O resources/test.bam
```

## Try in REPL

Clojure provides an interactive shell that is called REPL. In REPL, you can try Clojure codes quickly.

`lein repl` launches REPL in Leiningen project, which resolves dependencies.

```console
$ lein repl
nREPL server started on port 49451 on host 127.0.0.1 - nrepl://127.0.0.1:49451
REPL-y 0.3.7, nREPL 0.2.12
Clojure 1.8.0
Java HotSpot(TM) 64-Bit Server VM 1.8.0_05-b13
    Docs: (doc function-name-here)
          (find-doc "part-of-name-here")
  Source: (source function-name-here)
 Javadoc: (javadoc java-object-or-class-here)
    Exit: Control+D or (exit) or (quit)
 Results: Stored in vars *1, *2, *3, an exception in *e

user=>
```

### Reading SAM/BAM

`require` loads the specified namespaces into the current namespace.

```clojure
user=> (require '[cljam.core :refer [reader]]
                '[cljam.io :as io])
```

Opens `test.sam` with `reader` and reads its header information.

```clojure
user=> (with-open [r (reader "resources/test.sam")]
         (io/read-header r))
{:SQ [{:SN "ref", :LN 45} {:SN "ref2", :LN 40}]}
```

To read alignments,

```clojure
user=> (with-open [r (reader "resources/test.sam")]
         (doall (take 5 (io/read-alignments r))))
({:pnext 0, :tlen 0, :flag 16, :pos 29, :qname "r003", :rname "ref", :mapq 30, :qual "*", :options [], :rnext "*", :seq "TAGGC", :cigar "6H5M"}
 {:pnext 37, :tlen 39, :flag 163, :pos 7, :qname "r001", :rname "ref", :mapq 30, :qual "*", :options [{:XX {:type "B", :value "S,12561,2,20,112"}}], :rnext "=", :seq "TTAGATAAAGAGGATACTG", :cigar "8M4I4M1D3M"}
 {:pnext 0, :tlen 0, :flag 0, :pos 9, :qname "r002", :rname "ref", :mapq 30, :qual "*", :options [], :rnext "*", :seq "AAAAGATAAGGGATAAA", :cigar "1S2I6M1P1I1P1I4M2I"}
 {:pnext 0, :tlen 0, :flag 0, :pos 9, :qname "r003", :rname "ref", :mapq 30, :qual "*", :options [], :rnext "*", :seq "AGCTAA", :cigar "5H6M"}
 {:pnext 0, :tlen 0, :flag 0, :pos 6, :qname "x3", :rname "ref2", :mapq 30, :qual "??????????????????????????", :options [], :rnext "*", :seq "TTATAAAACAAATAATTAAGTCTACA", :cigar "9M4I13M"})
```

### Sorting SAM/BAM

`cljam.sorter` provides sorting functions.


```clojure
user=> (require '[cljam.core :refer [reader writer]]
                '[cljam.sorter :as sorter])
user=> (with-open [r (reader "resources/test.bam")
                   w (writer "resources/test.sorted.bam")]
         (sorter/sort-by-pos r w))
nil
```

The above code creates a sorted BAM file (`test.sorted.bam`).

```console
$ ls resources
test.bam  test.sam  test.sorted.bam
```

`cljam.sorter/sort-by-pos` accepts reader and writer as arguments. In this case, reader is the source BAM, and writer is the sorted BAM that will be created.

### Indexing BAM

To create a BAM index (BAI),

```clojure
user=> (require '[cljam.bam-indexer :as bai])
user=> (bai/create-index "resources/test.sorted.bam"
                         "resources/test.sorted.bam.bai")
nil
```

The index file (`test.sorted.bam.bai`) has generated.

```console
$ ls resources
test.bam  test.sam  test.sorted.bam  test.sorted.bam.bai
```

### Pileup

`cljam.pileup/pileup` calculates a simple pileup and returns it as a lazy sequence.

```clojure
user=> (require '[cljam.pileup :as plp])
user=> (with-open [r (reader "resources/test.sorted.bam" :ignore-index false)]
         (take 30 (plp/pileup r "ref" nil)))
(0 0 0 0 0 0 0 1 1 3 3 3 3 3 3 2 3 3 3 2 2 2 2 1 1 1 1 1 1 2)
```

`pileup` requires the BAI so that you need create it beforehand.

# Command-line interface

cljam provides a command-line interface to check its features quickly.

## Installation

```console
$ wget https://github.com/chrovis/cljam/releases/download/0.1.4/cljam
$ chmod +x cljam
```

Place `cljam` on your `$PATH` where your shell can find it (e.g. `~/bin`).

## Usage

TODO
[**Building the project**](#building-the-project)
&nbsp; &nbsp; &vert; &nbsp; &nbsp;
[**Configuration**](#configuration)
&nbsp; &nbsp; &vert; &nbsp; &nbsp;
[**Running an analysis**](#running-an-analysis)
&nbsp; &nbsp; &vert; &nbsp; &nbsp;
[**Understanding the output**](#understanding-the-output)
&nbsp; &nbsp; &vert; &nbsp; &nbsp;
[**References**](#references)

---

## Building the project

**_Before building, make sure to check:_**

- The system's default 'python' is linked to a python2 executable. Check by `python --version`.
- Either clang (preferred) or gcc is installed. `clang -v` or `gcc -v` to check version.

To build the project, run the commands below.

```sh
# First direct to project's root dir
cd ./

# Run configure
./configure

# Run 'make' to build LLVM
# This step should take around an hour on a commodity platform.
make

# Direct to analysis package folders,
# configure and make for each.
cd projects/poolalloc/
./configure
make

cd ../llvm-deps/
./configure
make
```

## Configuring and running an analysis

To use the static analysis tool, the user should provide

- Source code or compiled LLVM intermediate representation (IR)
- A configuration file containing
  - settings of several analysis parameters and features
  - entry point of analysis
  - labeling of variables

### Configuration

A sample configuration file is provided. See the documentation below on how to configure each entry.

```json
{
  "signature_mode": {
    "direction": 1,
    "pointer": 0,
    "custom": []
  },
  "lattice": {
    "levels": [
      {
        "name": "secret",
        "level": ["public", "private"]
      }
    ],
    "compartments": []
  },
  "source": [
    {
      "function": "main",
      "type": "variable",
      "name": "pk",
      "index": -1,
      "l": {
        "secret": "private"
      },
      "c": {}
    }
  ],
  "sink": [],
  "using_whitelist": true,
  "whitelist": [{ "name": "len" }],
  "entry": ["main"]
}
```

| Entry                              | Required           | Type          | Description                                                       |
| ---------------------------------- | ------------------ | ------------- | ----------------------------------------------------------------- |
| [signature_mode](#signature-mode)  | YES                | dict          |                                                                   |
| [lattice](#lattice)                | YES                | dict          |                                                                   |
| [source](#source-and-sink-element) | YES                | list (dict)   |                                                                   |
| [sink](#source-and-sink-element)   | YES (can be empty) | list (dict)   |                                                                   |
| entry                              | YES (can be empty) | list (string) | Defining the entry functions where the analysis should start with |
| using_whitelist                    | YES                | bool          | Whether to enable the whitelisting feature                        |
| [whitelist](#whitelist)            | YES (can be empty) | list (dict)   |                                                                   |

#### signature mode

| Entry     | Description | Required | Type        |
| --------- | ----------- | -------- | ----------- |
| direction | -           | YES      | int         |
| pointer   | -           | YES      | int         |
| custom    | -           | YES      | list (dict) |

#### lattice

| Entry        | Description | Required           | Type        |
| ------------ | ----------- | ------------------ | ----------- |
| levels       | -           | YES                | list (dict) |
| compartments | -           | YES (can be empty) | list (dict) |

#### source and sink element

| Entry    | Description | Required           | Type          |
| -------- | ----------- | ------------------ | ------------- |
| function | -           | NO                 | string        |
| type     | -           |                    | string        |
| name     | -           | YES                | string        |
| index    | -           | YES                | int           |
| l        | -           | YES                | dict (string) |
| c        | -           | YES (can be empty) | list (dict)   |

#### whitelist

Can be defined same as the source and sink elements, but usually a name is enough.

| Entry | Description | Required | Type   |
| ----- | ----------- | -------- | ------ |
| name  | -           | YES      | string |

### Running an analysis

## Understanding the output

## References

Python package [networkx](https://networkx.org/), used as the graph algorithm engine. [[DOCUMENTATION](https://networkx.org/documentation/stable/reference/algorithms/index.html)]

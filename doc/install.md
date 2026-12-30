# cephtools installation instructions

> **Note:** If you're reading this on GitHub, the `@SEMANTIC_VERSION@` placeholder below is replaced automatically at build time. To find the current version, visit the [latest release](https://github.com/umn-msi-lmnp/cephtools/releases).

## Introduction

There are two ways to install and use cephtools:

1. **Download a pre-built release** (Recommended) - Download a release tarball from GitHub, extract it, and use it immediately. No build process required.
2. **Clone the repo and build** - For developers or users who need specific commits or want to customize the tool.

Cephtools is not installed in a common location that is accessible to all MSI users like MSI-supported software. Choose the installation method that best fits your needs.

## Method 1: Download a Pre-Built Release (Recommended)

This is the easiest way to install cephtools. Pre-built releases are available on GitHub and require no compilation.

### Download a Release

1. Visit the [releases page](https://github.com/umn-msi-lmnp/cephtools/releases) to see all available versions
2. Download the `.tar.gz` file for your desired version
3. Extract the archive:

```bash
# Download the release. To install a different release, change only CEPHTOOLS_VERSION.
CEPHTOOLS_VERSION=@SEMANTIC_VERSION@
wget "https://github.com/umn-msi-lmnp/cephtools/releases/download/${CEPHTOOLS_VERSION}/cephtools-${CEPHTOOLS_VERSION}.tar.gz"

# Extract the tar.gz file
tar -xzf "cephtools-${CEPHTOOLS_VERSION}.tar.gz"

# Grant group read/write (and execute on directories/executables)
chmod -R g+rwX "cephtools-${CEPHTOOLS_VERSION}" "cephtools-${CEPHTOOLS_VERSION}.tar.gz"
```

### Load the cephtools module

Change into the extracted release directory and load its modulefile:

```bash
cd "cephtools-${CEPHTOOLS_VERSION}"
module load ./modulefile
```

The modulefile adds the cephtools `bin` directory to `PATH` and enables Bash command completion. Use tab completion to see options: `cephtools <TAB><TAB>`.

To load cephtools automatically in future Bash sessions, add a `module load` command containing the absolute modulefile path to `~/.bashrc`:

```bash
CEPHTOOLS_ROOT="$(pwd -P)"
printf 'module load "%s/modulefile"\n' "${CEPHTOOLS_ROOT}" >> "${HOME}/.bashrc"
```

Keep the extracted release at that location after adding it to `~/.bashrc`. Moving or deleting the directory will invalidate the saved modulefile path. Open a new Bash session or source `~/.bashrc` to apply the permanent configuration to the current session.

### Verify installation

```bash
cephtools --help
```

## Method 2: Clone the Repo and Build

This method is recommended for developers or users who need access to specific commits, unreleased features, or want to contribute to development.

### Clone the repository

- The cephtools repo is a public repo on GitHub, allowing anyone with access to [github.com](https://github.com) to view or clone the files.
- Cloning from GitHub can be done in two ways: using ssh keys or via https. The https method may require you to authenticate.

```bash
git clone git@github.com:umn-msi-lmnp/cephtools.git

# Or, if you do not have ssh key set up, try the https approach:
# git clone https://github.com/umn-msi-lmnp/cephtools.git

# Change into the source dir
cd cephtools
```

### Choose a version

Cloning the repo gives you full access to all tags and commits. Tagged versions should be stable, but the main branch contains the most current (possibly unstable) code.

```bash
# List available tags
git tag

# List recent commits
git log

# Switch to a specific tag or commit
git checkout tags/<tag_name>
git checkout <commit>
```

### Build the tool

The repo contains a makefile that will build the final program. By default, running `make` creates a `build` directory inside the cephtools directory.

```bash
make
```

If you want to build the program in a different location, specify a build/install directory by setting a PREFIX variable:

```bash
make PREFIX=/my/fav/build/dir
```

### Load the cephtools module

Load the modulefile produced by the build:

```bash
# If you built the tool with the default build prefix
module load ./build/modulefile

# Or, if you specified a PREFIX
module load /my/fav/build/dir/modulefile
```

The modulefile updates `PATH` and enables Bash command completion. Use tab completion to see options: `cephtools <TAB><TAB>`.

To load the default build automatically in future Bash sessions, add its absolute modulefile path to `~/.bashrc`:

```bash
CEPHTOOLS_ROOT="$(cd build && pwd -P)"
printf 'module load "%s/modulefile"\n' "${CEPHTOOLS_ROOT}" >> "${HOME}/.bashrc"
```

Keep the build directory at that location after adding it to `~/.bashrc`. For a custom `PREFIX`, use the absolute path to that prefix instead. Open a new Bash session or source `~/.bashrc` to apply the permanent configuration to the current session.

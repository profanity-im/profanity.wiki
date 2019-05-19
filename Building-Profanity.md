# Basic build workflow

## Dependencies

### Debian
```
apt-get install libssl-dev libexpat1-dev libncursesw5-dev libglib2.0-dev libnotify-dev libcurl3-dev libxss-dev libotr5-dev libgpgme11-dev autoconf-archive expect-dev tcl-dev libtool python-dev libgtk2.0-dev automake autoconf libtool pkg-config
```

libsignal-protocol-c and libgcrypt >= 1.7 are required for OMEMO.

### openSUSE

```
zypper in automake autoconf libtool glib2-devel gtk2-devel libcurl-devel libexpat-devel libgpgme-devel libmesode-devel libnotify-devel libotr-devel libuuid-devel ncurses-devel python3-devel readline-devel autoconf-archive libsignal-protocol-c-devel libgcrypt-devel
```

## Summary

Profanity uses the Autotools for it's build system. The Autotools consist of [Autoconf](http://www.gnu.org/software/autoconf/autoconf.html) and [Automake](http://www.gnu.org/software/automake/). This page doesn't go in any detail about the Autotools, but describes the commands needed to build Profanity, and brief descriptions of the various stages. You will also need `autoconf-archive`.

In summary, a complete clean build:

```
./bootstrap.sh
./configure
make clean
make
```

Once you've done this, if you are only changing some code:

```
make
```

The following sections describe each stage.

## Input files

* `configure.ac` – Macro definitions to configure profanity for the target environment (autoconf)
* `Makefile.am` – Template Makefile (automake)

These files are the inputs to generating the actual `configure` script and `Makefile` required to configure and compile Profanity.

## Generating a configure script

To generate the `configure` script:

`./bootstrap.sh`

This phase only needs to be run when changes have been made to `configure.ac`, however it does no harm to run it on every build. This phase also generates other files needed to create a `config.h` header (variables used in the main code), and a `Makefile` (used for compilation).

Why not just write `configure` yourself, instead of writing `configure.ac` and generating one with `bootstrap.sh`? Take a look at the generated `configure` script and you'll see why, there's a lot of work involved in writing a `configure` script.

The bootstrap.sh file is very simple, it just runs `autoreconf --install` see [autoreconf](http://www.gnu.org/savannah-checkouts/gnu/autoconf/manual/autoconf-2.69/html_node/autoreconf-Invocation.html)

## Configuring

Once the `configure` script has been generated, run it to configure profanity.

`./configure`

This will result in the following being generated, along with some other files:

```
src/config.h
Makefile
```

## Compiling

The following step will then compile Profanity:

`make`

Once you have run `./bootstrap.sh` and `./configure` once, if all you are doing is making code changes, then you only need to run `make` to recompile your changes.

To perform a clean build (i.e. remove all compiled files and recompile)

```
make clean
make
```

## Tests

All tests (unit and functional) can be run with

`make check`

Unit tests alone can be run with

`make check-unit`

## Install

Once you have compiled profanity with make, the executable will be available in the current directory:

`./profanity`

To install this version on your system, i.e. to be able to run it from anywhere:

`sudo make install`

This step is not really necessary when doing development (i.e. you can always run the version just compiled in the project directory), unless you want to have your development version available to any users on your system.

# macos specifics

```
brew install  autoconf autoconf-archive automake libtool pkg-config glib gnutls gpgme libotr libstrophe openssl ossp-uuid readline terminal-notifier
```

`openssl` is keg-only, which means it is not symlinked into /usr/local therefore pkg-config will fail when detecting the library and the build will fail. In order to fix this we need to add the openssl path to PKG_CONFIG_PATH.

```
export PKG_CONFIG_PATH="/usr/local/opt/openssl/lib/pkgconfig:$PKG_CONFIG_PATH"
```

# Useful links

* [GCC](https://gcc.gnu.org/)
* [Make](http://www.gnu.org/software/make/)
* [Autoconf](http://www.gnu.org/software/autoconf/autoconf.html)
* [Automake](http://www.gnu.org/software/automake/)

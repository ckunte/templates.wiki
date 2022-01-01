# Installation

## On MacOS

TUG by default offers a [MacTeX] version that is 4GB in size. It also provides a smaller [BasicTeX], which is about 93MB in size. The latter works just fine for my most use cases. Here is how it can be installed on a Mac using [Homebrew]:

```bash
$ brew install --cask basictex
```

Any additional desired package that does not exist in BasicTeX can easily be selectively installed using either the [TeX Live Manager][tlu] `tlmgr` (command line) or [TeX Live Utility][tlu] (GUI).

To install from a local mirror, see the page to set-up and install from a [local texlive mirror](https://github.com/ckunte/templates/wiki/Local-texlive-mirror).

### Additional packages

Any additional packages needed, I install them as below:

```bash
$ sudo tlmgr install datetime ebgaramond enumitem erewhon fmtcount ly1 \
newtx pdfpages pgfplots placeins pythonhighlight sectsty titling xstring
```

Note: MacTeX package as a whole is updated annually, and so for upgrading the package, one needs to run the following:

```bash
$ brew update
$ brew upgrade
```
One upgraded, additional packages will need to be re-installed again.

[MacTeX]: http://www.tug.org/mactex/index.html "MacTeX - TeX Users Group"
[BasicTeX]: http://www.tug.org/mactex/morepackages.html "More Packages - MacTeX - TeX Users Group"
[Homebrew]: https://brew.sh/ "The Missing Package Manager for macOS (or Linux) - Homebrew"
[tlm]: http://www.tug.org/texlive/tlmgr.html "tlmgr - TeX Live - TeX Users Group"
[tlu]: http://amaxwell.github.io/tlutility/GettingStarted.html "Getting Started"

## On Linux and Windows 10

Installing LaTeX on Linux or Windows 10 is described in the following steps:

1. Set-up operating environment first (for Windows 10 only)
2. Download and install texlive
3. Typeset

### Setup an environment in Windows 10

Unix or unix-like environment is ideal for text-processing including LaTeX, and therefore, setting-up a unix-like environment is highly recommended. Luckily, Windows has a few choices, and the following two are most prominent and useful to novice and pro users alike: (1) Cygwin, and (2) Ubuntu on Windows 10 via WSL. This note considers Cygwin as it is the easiest setup, without the need for an admin intervention, unlike WSL setup.

1. Install [Cygwin][c]. (For those without admin rights can install it in userspace via the `cmd` by first downloading the binary installation file, navigate to the downloaded location in `cmd` and type, say, `setup-x86-64.exe --no-admin` which brings up the installation window. (Note: To start with, install only what you need. You can always re-run setup to get more later, if something you need is missing.) It is best to install cygwin outside of "Program Files", say in a folder called "apps", i.e., "C:\apps\", which makes the path to access simpler.

2. See [[Bash]] to set up working environment.

[c]: https://www.cygwin.com/

### Download and install texlive

1. Open bash and run the following commands (one line at a time) --- find the [mirror](https://ctan.org/mirrors) closest to you:

    ```bash
    $ curl -LO http://mirror.aarnet.edu.au/pub/CTAN/systems/texlive/tlnet/install-tl-unx.tar.gz
    ```
    If `curl` is not available, then use `wget`:

    ```bash
    $ wget http://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz
    ```
    Once the file is downloaded, unzip it as below:

    ```bash
    $ tar -xvzf install-tl-unx.tar.gz
    ```
2. Once done, navigate to the unzipped folder that starts with `install-tl-` in bash, for example, type an initial part of the foldername and hit tab:

    ```bash
    $ cd install-tl-20181128
    ```
3. Install texlive

    Run the following command:

    ```bash
    $ ./install-tl
    ```
    These options are presented:

        ======================> TeX Live installation procedure <=====================

        ======>   Letters/digits in <angle brackets> indicate   <=======
        ======>   menu items for commands or options            <=======

        Detected platform: x86_64 with GNU/Linux
        
        <B> binary platforms: 1 out of 21

        <S> set installation scheme (scheme-full)

        <C> customizing installation collections
            47 collections out of 48, disk space required: 3734 MB

        <D> directories:
            TEXDIR (the main TeX directory):
              /usr/local/texlive/2018
            TEXMFLOCAL (directory for site-wide local files):
              /usr/local/texlive/texmf-local
            TEXMFSYSVAR (directory for variable and automatically generated data):
              /usr/local/texlive/2018/texmf-var
            TEXMFSYSCONFIG (directory for local config):
              /usr/local/texlive/2018/texmf-config
            TEXMFVAR (personal directory for variable and automatically generated data):
              ~/.texlive2018/texmf-var
            TEXMFCONFIG (personal directory for local config):
              ~/.texlive2018/texmf-config
            TEXMFHOME (directory for user-specific files):
              ~/texmf

         <O> options:
           [ ] use letter size instead of A4 by default
           [X] allow execution of restricted list of programs via \write18
           [X] create all format files
           [X] install macro/font doc tree
           [X] install macro/font source tree

         <V> set up for portable installation

        Actions:
         <I> start installation to hard disk
         <H> help
         <Q> quit

        Enter command: S

    At this point, it's really important to change the set installation scheme. Change from the default a --- full scheme to c --- small scheme (basic + xetex, metapost, a few languages) as below:

        Select scheme:

         a [ ] full scheme (everything)
         b [ ] medium scheme (small + more packages and languages)
         c [X] small scheme (basic + xetex, metapost, a few languages)
         d [ ] basic scheme (plain and latex)
         e [ ] minimal scheme (plain only)
         f [ ] ConTeXt scheme
         g [ ] GUST TeX Live scheme
         h [ ] teTeX scheme (more than medium, but nowhere near full)
         i [ ] XML scheme
         j [ ] custom selection of collections

        Actions: (disk space required: 3734 MB)
         <R> return to main menu
         <Q> quit

        Enter letter to select scheme: R

    Then continue the install:

        Actions:
         <I> start installation to hard disk
         <H> help
         <Q> quit

        Enter command: I

    This would install about 250-300 packages in all, instead of about 3000 packages (in full install), which can take a long time to install, and still miss important parts like `xdvipdfmx`, which are only available via option `c`. Then select `C` to include Additional fonts, which among other fonts includes EB Garamond, which is wonderful.

    Once installed, TeX Live needs to be added to the path, and the best way to do it is to add it to `.bashrc` as below:

    ```bash
    PATH=/usr/local/texlive/2018/bin/x86_64-linux:$PATH; export PATH
    MANPATH=/usr/local/texlive/2018/texmf-dist/doc/man:$MANPATH; export MANPATH
    INFOPATH=/usr/local/texlive/2018/texmf-dist/doc/info:$INFOPATH; export INFOPATH
    ```
    Reload `.bashrc`:

    ```bash
    $ . ~/.bashrc
    ```
    Now to add some packages I need:

    ```bash
    $ sudo tlmgr install datetime ebgaramond enumitem erewhon fmtcount ly1 \
    newtx pdfpages pgfplots placeins pythonhighlight sectsty titling xstring
    ```
## Typeset 

Once installed, the command to compile a LaTeX file is easy:

```bash
$ xelatex somefile.tex
```

To enable multiple runs, add this function to `.bashrc` or `.zshrc` file:

```bash
# Usage: run <n> xelatex somefile.tex, where <n> is the number of times to run
run() {
    number=$1
    shift
    for i in `seq $number`; do
        $@
    done
}
```

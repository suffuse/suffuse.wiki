# PathFS

Here's my PATH. It's typical of command line users.

```bash
% echo $PATH
/Users/paulp/.opam/system/bin:/Users/paulp/.psp/bin:/Users/paulp/bin:/Users/paulp/bin-map:/Users/paulp/bin-generate:/Users/paulp/bin-fold:/inst/bin:/inst/libscala/bin:/Users/paulp/Library/Haskell/bin:/Users/paulp/.cabal/bin:/Users/paulp/.gem/bin:/Users/paulp/.opam/system/bin:/usr/local/bin:/usr/local/sbin:/bin:/usr/bin:/sbin:/usr/sbin:/usr/libexec:/usr/local/opt/ruby/bin:/l/graal/mxtool:/usr/local/opt/ccache/libexec:/usr/local/Cellar/gettext/0.18.3.2/bin:/inst/pfff/bin:/inst/mercury/bin:/inst/dbuild-0.9.1/bin:/inst/depot_tools:/Users/paulp/.local/bin:/Users/paulp/.nix-profile/bin:/Users/paulp/.nix-profile/sbin:/inst/gocode/bin:/usr/local/opt/gettext/bin:/Users/paulp/.opam/4.01.0/bin
```

A string like that is unmaintainable, uncomposable, un- a lot of things, so I don't store my path like that. Instead I have a flat file ```~/.path``` with one entry to a line, like this:

```bash
% cat ~/.path
~/.psp/bin
~/bin
~/bin-map
~/bin-generate
~/bin-fold
...
```

A program runs on shell startup to assemble the path. If I change ~/.path, the path isn't updated in existing shells, only in new shells.

Under suffuse my PATH looks like this.

```bash
% echo $PATH
/path/bin
```

The programs found in ```/path/bin``` are exactly which would be found at any given moment by accumulating all the programs in all the directories in ```~/.path```.

And much more:

- Globs or regexes for multiple directories and substitutions, e.g. ```~/bin*```
- Arbitrary embedded logic, e.g. ```/a/%LATEST%/bin``` could expand to ```/a/1.0.0/bin``` today and ```/a/1.0.1/bin``` tomorrow after 1.0.1 is installed
- Any programs can be filtered out, transformed, or redirected based on any condition - e.g. /usr/bin need not be all-or-nothing
- Each invocation of a program is recorded for analysis, especially what is used the most and what is never used
- Filesystem notifications allow us to cache the calculated path - we only need observe ```.path``` and relevant directories
- Programs which occur more than once on the PATH are easily identified, e.g. in ```/path/shadowed```
- Trivally perform operations on all programs on the path, e.g. grep, static dependency analysis, etc.

Imagine there is a path directory which holds programs A and B, and another directory in front of that with only B. When program A invokes unqualified "B" and that is not the B next to which it resides, this is very suspicious. Such events are detected and logged under suffuse.

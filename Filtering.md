# Filtering a filesystem

## OSX

Any power OSX user is painfully familiar with .DS_Store, a file which OSX creates in any directory where the Finder is used. The only tool I know which transparently suppresses .DS_Store is [asepsis](http://asepsis.binaryage.com/) which offers this motivation, which I share:

*I'm a developer and I run Finder with TotalFinder and I have enabled display of hidden files. Also I run a lot of command-line tools via terminal. The problem is that sometimes .DS_Store files get into a way. I hate when my clean new folders get polluted by those small tiny files holding unimportant garbage. I hate when I zip a folder using some unix command and it includes .DS_Store files in the archive. I hate when I visit a network volume and that pollutes its content with those nasty files. To put it simply I don't want my geeky Windows friends to laugh at me because this makes me look incompetent.*

Though asepsis works in a narrow sense, it breaks on every OSX upgrade at which point the wrapper must be manually reinstalled. It's a whole piece of software with its own bugs, its own list of supported versions, and its own set of unintended consequences. Any day a new version of OSX might cause it to stop working in a more permanent way, and we would be at the mercy of the developer. Consider the complexity:

*At core Asepsis provides a dynamic library DesktopServicesPrivWrapper which gets loaded into every process linking against DesktopServicesPriv.framework. It interposes some libc calls used by DesktopServicesPriv to access .DS_Store files. Interposed functions detect paths talking about .DS_Store files and redirect them into a special prefix folder. This seems to be transparent to DesktopServicesPriv. Additionally Asepsis implements a system-wide daemon asepsisd whose purpose is to monitor system-wide folder renames (or deletes) and mirror those operations in the prefix folder.*

The footprint of this solution beggars the imagination, because **asepsis exists solely to filter a single name out of the visible filesystem.**

## Git

```
git config --global core.excludesfile ~/.gitignore-global
echo .DS_Store > .gitignore-global
```

That's 100% of the benefit offered by asepsis. The git filesystem has an entry point for filtering unwanted names.

The git mechanism is still needlessly limited and "gitignore hell" is increasingly common.

## Suffuse

The complexity of the git solution, but filter based on **anything**.

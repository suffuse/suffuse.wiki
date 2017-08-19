# Related Work

(To be) links to projects, papers, and other documentation relevant to the effort.

### [NTFS](https://en.wikipedia.org/wiki/NTFS)
> NTFS (New Technology File System) is a proprietary file system developed by Microsoft.

### [Plan9](http://plan9.bell-labs.com/plan9/)
> Plan 9 from Bell Labs is a research system developed at Bell Labs starting in the late 1980s.

### [FUSE](http://fuse.sourceforge.net/)
> With FUSE it is possible to implement a fully functional filesystem in a userspace program.

### [ZFS](https://en.wikipedia.org/wiki/ZFS)
> ZFS is a combined file system and logical volume manager designed by Sun Microsystems.

### [ReFS](https://en.wikipedia.org/wiki/ReFS)
> Resilient File System (ReFS), codenamed "Protogon", is a Microsoft proprietary file system introduced with Windows Server 2012 with the intent of becoming the "next generation" file system after NTFS.

### [procfs](http://en.wikipedia.org/wiki/Procfs)
> The proc filesystem (procfs) is a special filesystem in Unix-like operating systems that presents information about processes and other system information in a hierarchical file-like structure ...

### [Fixing Unix/Linux/POSIX Filenames: Control Characters (such as Newline), Leading Dashes, and Other Problems](http://www.dwheeler.com/essays/fixing-unix-linux-filenames.html)
> This article will try to convince you that adding some tiny limitations on legal Unix/Linux/POSIX filenames would be an improvement. Many programs already presume these limitations, the POSIX standard already permits such limitations, and many Unix/Linux filesystems already embed such limitations — so it’d be better to make these (reasonable) assumptions true in the first place.

### [Asepsis](http://asepsis.binaryage.com/)
> Asepsis prevents creation of .DS_Store files. It redirects their creation into a special folder.

### [JNA FileMonitor](http://ochafik.free.fr/Java/src/jna/FileMonitor.java)
> Provides notification of file system changes. Actual capabilities may vary slightly by platform.

### [libuv](https://github.com/libuv/libuv)
> libuv is a multi-platform support library with a focus on asynchronous I/O.

### [Plumbing and Other Utilities](http://doc.cat-v.org/plan_9/4th_edition/papers/plumb)
> Plumbing is a new mechanism for inter-process communication in Plan 9, specifically the passing of messages between interactive programs as part of the user interface. Although plumbing shares some properties with familiar notions such as cut and paste, it offers a more general data exchange mechanism without imposing a particular user interface.

### [Inferno File Protocol, Styx](http://www.vitanuova.com/inferno/man/5/0intro.html)
> The Inferno File Protocol, Styx, is used for messages between clients and servers. The current version of Styx is identical to Plan 9's 9P2000. A client transmits requests (T-messages) to a server, which subsequently returns replies (R-messages) to the client. The combined acts of transmitting (receiving) a request of a particular type, and receiving (transmitting) its reply is called a transaction of that type.

### [JavaFS](https://github.com/puniverse/javafs)
> Java filesystems as FUSE
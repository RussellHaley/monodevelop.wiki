Okay, from their README.md, the following are dependancies:
 - Mono 3.0.4
 -  Mono.Addins 0.6
 - Gtk# 2.12.10
 - monodoc 1.0  
 - cmake
 - libssh2

These an all be installed from pkg or ports except monodoc which is now part of mono-tools. mono-tools is available on Github from mono but it's also part of the submodules. I left mono-tools out and didn't need it yet. Mono-addins 1.1 adds gtk-sharp20 and some other dependancies:
- gtk-sharp20: 2.12.10_3
- p5-XML-LibXML: 2.0124,1
- p5-XML-NamespaceSupport: 1.11_1
- p5-XML-SAX: 0.99_2
- p5-XML-SAX-Base: 1.08_1


Undeclared dependancies:
These are discovered while running the configure script. The list is much longer and we will need to get the whole list from the script output to make our port file work. 
  - automake & autoconf
    - pkg install automake # also gets autoconf

  - fhsarp: http://fsharp.org/use/freebsd/
    - pkg install fsharp  #installs 3.1.2.5?

  - gnome-sharp-2.0
    - pkg install gnome-sharp #-> 2.24.2

After that gmake started building and downloaded submodules it started a nuget restore which failed with:

    making all in .
    gmake[2]: Entering directory '/usr/home/russellh/Git/monodevelop/main'
    if test -f "./buildinfo"; then cp "./buildinfo" "./build/bin/buildinfo"; else ./../scripts/configure.sh gen-buildinfo "./build/bin"; fi
    Updated build information
    Release ID: 601004977
    Git revision: c40ef7faa0ed0b71a8113e55dfa1f4926b3d9a84
    Build date: 2016-06-20 22:28:14-07
    touch vcrevision
    mono .nuget/NuGet.exe restore
    WARNING: Error: SendFailure (Error writing headers)
    WARNING: Error: SendFailure (Error writing headers)
    Unable to find version '2.8.2' of package 'NuGet.CommandLine'.
    Unable to find version '2.6.4' of package 'NUnit.Runners'.
    Makefile:1123: recipe for target 'restore-packages' failed
    gmake[2]: *** [restore-packages] Error 1
    gmake[2]: Leaving directory '/usr/home/russellh/Git/monodevelop/main'
    Makefile:657: recipe for target 'all-recursive' failed
    gmake[1]: *** [all-recursive] Error 1
    gmake[1]: Leaving directory '/usr/home/russellh/Git/monodevelop/main'
    Makefile:31: recipe for target 'all-recursive' failed
    gmake: *** [all-recursive] Error 1

I haven't found which makefile runs the restore-packages target yet. This target was also a problem in my previous builds. The great google reminded me that we need to run mozroots to download certificates:

    mozroots --import --sync

This used to work but it currently fails:

    sudo mozroots --import --sync
    Mozilla Roots Importer - version 4.2.3.0
    Download and import trusted root certificates from Mozilla's MXR.
    Copyright 2002, 2003 Motus Technologies. Copyright 2004-2008 Novell. BSD licensed.

    Downloading from 'http://mxr.mozilla.org/seamonkey/source/security/nss/lib/ckfw/builtins/certdata.txt?raw=1'...
    Couldn't retrieve the file using the supplied information.


Bummer. I tried just openning the file in a browser and got an error:

    https://hardhat.cdn.mozilla.net/en-US/outages.html

Double bummer.

okay that's all for tonight. 
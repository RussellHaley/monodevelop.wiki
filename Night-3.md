So the last time we were here the build failed with missing api calls against the f-sharp installation. I looked into it and the current version of f-sharp in ports is 3.1.2.5. According to Wikipedia, the stable release is 4.0 as of July last year. :/

I guess we'll have to add that to the new mono teams list of supported software? Okay then:

    git clone https://github.com/fsharp/fsharp.git

I checked the ports dir and there was no patch files associated with the older version so it's a good bet that it will just build. It's running now. 

   ./autogen.sh --prefix=/usr/local
   gmake

Fsharp installed with no problems. I tried the monodevelop build again but it failed in a different spot. The culprit?

    PCL Reference Assemblies not installed.

Okay, so Portable Class Library. This ensures that whatever you write against mono works against any other supported platforms: i.e. Windows,Android iOS. So basically we need some.net binaries in order to compare against the code we get out of mono. After much digging I found that this little tidbit:

https://github.com/gentoo/dotnet/issues/111
and
http://lastexitcode.com/blog/2014/11/16/InstallingPortableClassLibrariesForXamarinStudio/

So after much probing around, I realized there was an xbuild-frameworks folder under /usr/local/lib/mono/ that looked similar to something I saw in one of the postings (second one I think). I started digging and thought that maybe I needed to import the PCL files into there myself. However, on closer inspection, I realized that there is a directory called .NETFramework that doesn't show up when I just run ls. tee hee. Okay, it's late and I need sleep. 

Russ
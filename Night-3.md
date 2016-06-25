So the last time we were here the build failed with missing api calls against the f-sharp installation. I looked into it and the current version of f-sharp in ports is 3.1.2.5. According to Wikipedia, the stable release is 4.0 as of July last year. :/

I guess we'll have to add that to the new mono teams list of supported software? Okay then:

    git clone https://github.com/fsharp/fsharp.git

I checked the ports dir and there was no patch files associated with the older version so it's a good bet that it will just build. It's running now. 

   ./autogen.sh --prefix=/usr/local
   gmake

Fsharp installed with no problems. I tried the monodevelop build again but it failed in a different spot. The culprit?

PCL Reference Assemblies not installed.

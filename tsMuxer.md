# Context

Firstly: it does feel a bit odd to include txMuxer in a list of unfinished projects despite it having so many releases and it being quite widely used but that's just where I feel the project is. I came to tsMuxer as a user of Universal Media Server. There was a `tsMuxeR` engine available but the binaries seemed pretty old. People over at the VideoHelp forum mentioned that the author stopped updating the software and nobody knew how to contact them.

Well, I do love a challenge so I tracked them down and convinced them to open-source the software. I created a forum thread on VideoHelp to drum up interest: https://forum.doom9.org/showthread.php?t=176668. 

# Early Struggles

I will freely admit I am not a C++ developer so my earliest struggles were mostly with trying to get packaging and distribution pipelines working. I wanted to use one Docker container to cross-compile binaries for Windows, Mac and Linux. [I even blogged about it](https://medium.com/tsmuxer-development-blog/creating-a-cross-platform-build-environment-in-docker-6f738bd4f940). With hindsight this was probably too ambitious, as over time we switched to using native GitHub runners. I also didn't have any Mac or Windows devices to test on which made things trickier.

I'm very grateful to Daniel K and Jean-Claude for coming on and contributing so massively to tsMuxer. Without those two the project would have just died a death to be honest. I did learn quite a bit in those early days, [I even wrote a blog post about those experiences](https://medium.com/tsmuxer-development-blog/thoughts-about-starting-out-as-an-open-source-project-bef055fea911).

# Later Struggles

As most of the large pieces of development work all got completed we started to move into more of a bug-fixing and maintenance mode. It was at this point Daniel K let me know he had to step away from tsMuxer. I understood completely, as I was starting to step away a bit myself. Once I started a new job my focus on tsMuxer was completely pulled away, and now I rarely look at the repository. I am extremely thankful that Jean-Claude is still active, as without them the project would be pretty much abandoned!

I am surprised and a little humbled that the original forum thread on VideoHelp is still going, with people still making suggestions, creating bug reports and generally discussing tsMuxer. I was a little embarrassed to see someone earlier this year thanking justdan96, "the developer", since I barely do anything with tsMuxer any more.

# Conclusion

I suppose I shouldn't see tsMuxer as unfinished. I don't really own it any more but that is absolutely fine and completely normal with open source. It isn't mine. It belongs to the community.

It also gave me another rabbit hold to explore, in FoxSDK/IsoSDK and DiskButler.
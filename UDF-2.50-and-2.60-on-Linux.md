# Context

For tsMuxer we had to look at creating Blu-ray disks. Unfortunately for Linux there is no support for disks formatted as UDF 2.50 or 2.60, which is what Blu-ray video uses. We developed the functionality so that tsMuxer could create Blu-ray (UDF 2.50) ISOs and left the burning of the disks up to the user. The whole episode did make me want to look at how to read and write UDF 2.50/2.60 filesystems on Linux.

# Nero Linux 4

Nero Linux 4 is a very old piece of shareware created that could read and write UDF 2.50 and UDF 2.60 filesystems. [I blogged about getting the software set up on a modern distribution](https://medium.com/@justdan96/using-nerocmd-in-ubuntu-19-10-627c5b157fed). Given how old that bit of software is it probably isn't something we should be relying on!

# FoxSDK/IsoSDK

I found a cross-platform library called FoxSDK that claimed to have full UDF 2.50 and 2.60 support. The library was proprietary but had various non-commercial licencing options and even had a source-available option if you were willing to pay. I ended up playing with the software a little bit and even contacted the author about some issues I was having.

In May of 2023 I had another look at FoxSDK but saw two things. It had been renamed to IsoSDK and now the website was offline. I emailed the developer, Ingo, and he told me that since he started a new job he closed down the project. When I asked about open-sourcing IsoSDK he said his old business partner wanted 2300 Euros to make the project open source.

As neither of us had that sort of money down the back of the sofa we decided to leave it, Ingo mentioned trying again next year and I didn't want to push the issue too hard. Nevertheless a fully open source library would be fantastic if it could happen. I can see that Ingo has [created a new website for IsoSDK on GitHub](https://ognif.github.io/isosdk), with an [associated GitHub repository](https://github.com/ognif/isosdk), so perhaps the project isn't completely dead?

# DiskButler

DiskButler was a cross-platform disk mastering suite, similar to Nero Linux 4, but completely based on the FoxSDK. I have forked the repository, made a few amendments and then created an AppImage. With these changes I have also [released a new version](https://github.com/justdan96/diskbutler/releases/tag/2.4.7.7). With IsoSDK getting a new home on GitHub I wonder if it would be possible to port DiskButler to use IsoSDK from this repo, rather than relying on an older version of FoxSDK?
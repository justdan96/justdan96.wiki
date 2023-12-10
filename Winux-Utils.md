# WinuxUtils

**Last Updated: 2023-12-10**

## Context

[UnxUtils](https://unxutils.sourceforge.net/) is a (rather old) collection of utilities from GNU/Linux systems that have been ported to Windows. There are newer variations of similar things available but they are all quite a bit "heavier" than UnxUtils. Even though I use Linux on all my systems at home at the time I had to use a Windows laptop at work. I found the lack of GNU utilities rather irritating, and UnxUtils actually helped bridge that gap.

After a while I started to wonder about creating a more recent version of UnxUtils, but instead of using the full-fat GNU versions of the utilities I could use the lightweight versions offered by `toybox`, `sbase`, `9base`, `heirloom` and similar projects.

## Method

Basically I have created a Fedora container which has `cygwin` installed, and then a `justfile` which clones various repositories and compiles them with `cygwin`. 

## Status

I have got this project into a working state, but haven't released it yet. I have got some amendments merged (or fixed in alternative ways) into `toybox`, for example https://github.com/landley/toybox/pull/415 and https://github.com/landley/toybox/pull/416.

Also in order to facilitate this I had to fork yselkowitz's cygwin-openssl to provide newer versions: https://github.com/justdan96/cygwin-openssl.
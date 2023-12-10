# 7-Zip Static Build for Linux

7-Zip is an incredibly popular application for managing lots of archive formats. Until the middle of 2021, Linux was only supported through an unofficial fork. Once Linux support was announced people started trying to get it integrated into Linux distributions. 

One path I took was trying to create a version that is statically linked, so it could be portable across distributions. To do this I created a Docker container that, once built, created the 7-Zip binary statically linked. 

One wrinkle I found along the way was there being relatively few MASM-compatible ASM compilers for Linux, and in particular few that compiled easily from source. I settled on UASM but even that needed a few patches to get things working.

UASM now has a stable version that doesn't need any patches, and the UASM package for Arch that I made a very small contribution to has even graduated from the AUR to the [Arch Community repository](https://archlinux.org/packages/extra/x86_64/uasm/).

The way I made this binary is similar to how I've done it in other projects but I now regret doing it this way. I think it makes more sense to have the Docker image with everything you need to compile the program but have the actual logic for compiling the program in something else, like a `Makefile` or a `justfile`. That also means you can integrate the building of the program into a GitHub workflow, to make releases easier.

In any case, the repository is here: https://github.com/justdan96/7zip_static
SWBFII XEMU setup Guide

Playing SWBFII on XEMU can be awesome!

First, there are a few things that you will want to do:
1. Download and setup XEMU for basic usage.
1. Configure Networking (so that we can use FTP and configure video modes)
1. Transfer Save Files (if you like)

[XEMU Website](https://xemu.app/)

[Basic setup video](https://youtu.be/qaRnM5DW2Tw?si=AW0SozDYulVsEz8_)
 * This video will get you setup Quickly for basic XEMU usage.

[Networking Setup Video](https://www.youtube.com/watch?v=RdnhiXPdlgE)
 * Setup XEMU so that we can FTP to the HDD (with the HEXEN iso mentioned below).
 * [Networking setup documentation from XEMU website](https://xemu.app/docs/networking/ )

[HEXEN Dash ISO](https://drive.google.com/file/d/1QHfaJB5ZiyBDtXIFAIjdcosOa1hoksba/view)
 * This is an easy to use dashboard that will enable file transfer onto and off of your XEMU HDD.
 * You can use this to transfer DLC files onto your XEMU and launch the DLC installers.
 * If you have other apps on your Modded OG XBOX you can copy them from there and over onto onto your XEMU HDD using this.
 * You can use this to launch XBMC to configure Video settings (Widescreen, 720p)


## Building an ISO for XBOX SWBFII
If you are modding the base game using the alt-addon system or otherwise wish to create a working xbox iso for SWBFII you can use [extract-xiso](https://github.com/XboxDev/extract-xiso) to quickly create (or extract the contents of) an xbox iso (takes about 20 seconds on my fast SSD).
 * Extract ISO: ```extract-xiso.exe -x StarwarsBattlefront2.iso```
 * Create ISO: ```extract-xiso.exe -c <FolderName>```
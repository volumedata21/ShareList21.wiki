## TL;DR
Acceptable: `Movie Name (2026).mkv`<br>
Good: `Movie Name (2026) - 4k.mkv`<br>
Great: `Movie Name (2026) - 4k [REMUX].mkv`<br>
Best: `Movie Name (2026) - 4k [REMUX Blu-ray].mkv`<br>
Edition Version: `Movie Name (2026).4k {edition-Directors Cut} [REMUX Blu-ray].mkv`
## How to name your movie files
SL21 relies on Plex's naming scheme and brackets for the rest. The important information at a glance are what is the resolution and what is the source. Source refers to Blu-ray, DVD, or web download (WEB-DL). REMUX means this is a bit-for-bit version of the media. <br>
### REMUX
If you know your media is the bit-for-bit best tag it as [REMUX]. This means you burned the movie from a disc source (Blu-ray or DVD) and never compressed it. For example, if you used MakeMKV to get your media that file is a REMUX. But if you took that mkv file and compressed with handbrake, it's not a REMUX. <br>
### Source
If you know your media's source you should tag it. Sources include:<br>
- [Blu-ray]
- [DVD]
- [WEB-DL]

The source does not define a REMUX. For example, the source can be [Blu-ray] but if you compressed it then it's not a REMUX. You can also have a [REMUX WEB-DL] if you know you downloaded the best quality version. For example years ago it was popular for comedians to put out specials you could download that would have been the highest version available.<br>
### Editions
Plex's naming for editions is slightly different. The resolution (1080p, 4k, etc) come after the year with a period when using an edition. SL21 will properly tag editions so you'll know at a glance which editions of a film you own.
## Additional Tags
Plex will ignore what it calls 'Optional Info'. This is information placed in brackets. You can place information inside of brackets such as audio codecs or compression. Some tags may be supported with tags by SL21 in the future. SL21 will only look for source, REMUX, and resolution data within the brackets. Resolution data is not needed within the brackets but if it's missing from the front part of the filename SL21 will look here for that information.
## Official Plex documentation on naming movies<br>
[Naming and organizing movies](https://support.plex.tv/articles/naming-and-organizing-your-movie-media-files/)<br>
[Multi Version Movie Naming](https://support.plex.tv/articles/200381043-multi-version-movies/)<br>
[Movie versions and editions](https://support.plex.tv/articles/multiple-editions/)
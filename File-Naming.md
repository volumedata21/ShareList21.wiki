# Movie File Naming

### Examples:
Typical movie example for movies with one file or multiple resolutions.
```
The Godfather (1972) - 4k.mkv
The Godfather (1972) - 1080p.mkv
The Godfather (1972) - 480p.mkv
```

### Examples using IMDB tagging:
This can help with pulling correct movie information from IMDB or TheTVDB
```
/Movies
   /Batman Begins (2005) {imdb-tt0372784}
      Batman Begins (2005) {imdb-tt0372784}.mp4
```

### Examples using editions, versions, resolutions and codecs:<br>
```
/Media
   /Movies
      /Blade Runner (1982)
         Blade Runner (1982).mp4
      /Blade Runner (1982) {edition-Director's Cut}
         Blade Runner (1982).1080p.h264 {edition-Director's Cut}.mp4
         Blade Runner (1982).1080p.hevc {edition-Director's Cut}.mkv
         Blade Runner (1982).4k.h264 {edition-Director's Cut}.mp4
         Blade Runner (1982).4k.hevc {edition-Director's Cut}.mkv
```

### Simplified Example<br>
Works when there is a singular movie file.<br>
```The Godfather (1972).mkv```
<hr>

### Official Plex documentation on naming<br>
[Naming and organizing movies](https://support.plex.tv/articles/naming-and-organizing-your-movie-media-files/)<br>
[Multi Version Movie Naming](https://support.plex.tv/articles/200381043-multi-version-movies/)<br>
[Movie versions and editions](https://support.plex.tv/articles/multiple-editions/)
# Design Decisions – BeatHub

## Why did you reference Songs in the Playlist instead of embedding them?
Songs were referenced instead of embedded to prevent data duplication and support scalability. A song can exist in multiple playlists, and referencing ensures a single source of truth while keeping playlist documents lightweight.

## Why did you reference the Artist in the Song model?
Referencing the artist directly in the song model improves query performance by allowing direct access to artist information without traversing through the album. This is a practical optimization for a read-heavy application.
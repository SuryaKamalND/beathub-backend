1. Why are Songs referenced in the Playlist instead of embedded?

Because the same song can belong to multiple playlists.
If songs were embedded, the song data would be duplicated in every playlist, causing data redundancy and update problems.
Referencing keeps the data normalized and avoids duplication.

2. Why is Artist referenced in the Song model?

Because an artist can create multiple songs, and artist information is shared across those songs.
Referencing allows storing artist data once and linking it to many songs, making updates easier and maintaining consistency.
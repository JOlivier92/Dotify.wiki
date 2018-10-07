# Sample State
``` JS
{
  entities: {
    users: {
         1: {
              id: 1,
              username: "username",
              email: "email",
              saved_songs:
              followed_playlists: [22, 14]
              followed_artists: [1, 33]
              followed_songs: [5, 12]
              followed_users: [2, 8, 41]
              saved_songs: [23, 18]
              saved_albums: [2, 19, 74]
         },
         2: {
              id: 2,
              username: "other_username",
              email: "other_email",
              saved_songs:
              followed_playlists: [23, 74, 192]
              followed_artists: [1, 33, 84]
              followed_songs: [5, 18, 443]
              followed_users: [2, 3, 4]
              saved_songs: [23, 4, 1, 18]
              saved_albums: [2, 3, 5]
         }
    },     
    songs: {
         1: {
          id: 1,
          title: "title",
          album_id: 84,
          artist_id: 23,
          length: 125,
          plays: 28726,
        },
          2: {
           id: 2,
           title: "other_title",
           album_id: 854,
           artist_id: 232,
           length: 203,
           plays: 1574,
         }
    },
    playlists: {
         1: {
          id: 1,
          title: "playlist_title",
          creator_id: 4,
          contained_song_ids: [1, 3, 2, 44, 182, 94]
        },
          2: {
           id: 2,
           title: "other_playlist_title",
           creator_id: 43,
           contained_song_ids: [1, 9, 5, 45, 43, 122, 24]
         }
    },
    artists: {
          1: {
           id: 1,
           name: "name",
           plays: 18
         },
          2: {
           id: 2,
           name: "other_name",
           plays: 1890712
         }
    },
    albums: {
          1: {
           id: 1,
           name: "album_title",
           artist_id: 82
           contained_song_ids: [1, 9, 5, 45, 43, 122, 24]
          },
          2: {
           id: 2,
           name: "other_album_title",
           artist_id: 28
           contained_song_ids: [2, 10, 6, 46, 133, 224]
          }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    currentUserId: 827
  }
}
```
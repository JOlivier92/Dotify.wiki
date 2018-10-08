# Sample State
``` JS
{
  entities: {
    users: {
         1: {
              id: 1,
              username: "username",
              email: "email",
              followedPlaylists: [22, 14],
              followedArtists: [1, 33],
              followedUsers: [2, 8, 41],
              savedSongs: [23, 18],
              savedAlbums: [2, 19, 74]
         },
         2: {
              id: 2,
              username: "other_username",
              email: "other_email",
              followedPlaylists: [23, 74, 192],
              followedArtists: [1, 33, 84],
              followedUsers: [2, 3, 4],
              savedSongs: [23, 4, 1, 18],
              savedAlbums: [2, 3, 5]
         }
    },     
    songs: {
         1: {
          id: 1,
          title: "title",
          artistId: 23,
          length: 125,
          plays: 28726,
        },
          2: {
           id: 2,
           title: "other_title",
           artistId: 232,
           length: 203,
           plays: 1574,
         }
    },
    playlists: {
         1: {
          id: 1,
          title: "playlist_title",
          creatorId: 4,
          containedSongIds: [1, 3, 2, 44, 182, 94]
        },
          2: {
           id: 2,
           title: "other_playlist_title",
           creatorId: 43,
           containedSongIds: [1, 9, 5, 45, 43, 122, 24]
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
           artistId: 82
           containedSongIds: [1, 9, 5, 45, 43, 122, 24]
          },
          2: {
           id: 2,
           name: "other_album_title",
           artistId: 28
           containedSongIds: [2, 10, 6, 46, 133, 224]
          }
    },
    follows: {
          1:  {
           id: 1,
           user_id: 17
           followable_id: 24
           followable_type: "artist"
          },
          2:  {
           id: 2,
           user_id: 14,
           followable_id: 17,
           followable_type: "user"
          },
          3:  {
           id: 3,
           user_id 14,
           followable_id: 928,
           followable_type: "playlist"
          }
      },
      saves: {
           1: {
            id: 1,
            user_id: 12,
            saveable_id: 824,
            saveable_type: "song"
           },
           2: {
            id: 2,
            user_id: 14,
            saveable_id: 21,
            saveable_type: "album"
           }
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
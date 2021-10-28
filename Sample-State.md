```
{
  entities: {
    documentaries: {
      1: {
        id: 1,
        title: "History 101",
        description: "Infographics and archival footage deliver bite-size history lessons on scientific breakthroughs, social movements and world-changing discoveries.",
        year: 2020,
        rating:"TV-14",
        genreIds: [1, 2],
        episodeId: [1,2]
      },
      2: {
        id: 2,
        title: "The mind explained",
        description: "Ever wonder what's happening inside your head?",
        year:2019,
        rating:"TV-14",
        genreIds: [1, 3],
        episodeId: [3,4]
      },
      3: {
        id: 3,
        title: "House of Secrets: The Burari Deaths",
        description: "Suicide, murder... or something else? This docuseries examines chilling truths...",
        year: 2021,
        rating:"TV-MA",
        genreIds: [2],
        episodeId: [5]
      }
    },
    users: {
      15: {
        id: 15,
        email: "akshay@gmail.com",
        profilesIds: [1, 2, 3]       
      },
    },
    profiles: {
        1: {
           id: 1, 
           user_id: 15,
           profile_name: "Akshay"
        }
    },
    genres: {
        1: {
           id: 1, 
           genre: "Science & Nature Docs"
        },
        2: {
           id: 2, 
           genre: "Social & Cultural Docs"
        }
        3: {
           id: 3, 
           genre: "Science & Nature TV"
        }
    },
    documentaries_genres: {
        1: {
           id: 1, 
           genre_id: 2,
           documentary_id: 2
        },
        2: {
           id: 2, 
           genre_id: 1,
           documentary_id: 2
        },
        3: {
           id: 3, 
           genre_id: 3,
           documentary_id: 2
        }
    },
    episodes: {
        1: {
           id: 1, 
           title: "Memory",
           documentary_id: 2,
           description:"How does remembering work? Delve into the way the brain stores, processes and retrieves memories.",
           runtime:20
        },
        2: {
           id: 2, 
           title: "Dreams",
           documentary_id: 2,
           description:"Why do we dream? When the lights go out, interesting things happen in the brain and body.",
           runtime:19
        },
        3: {
           id: 1, 
           title: "Anxiety",
           documentary_id: 2,
           description:"Feeling anxious? You are not alone.",
           runtime:21
        }
    },
    my_lists: {
      1: {
        id: 1,
        profile_id: 1, 
        documentary_id: 2
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 15 }
}
```
```js
{
    entities: {
        movies: {
            1: {
                id: 1,
                title: "Akira",
                year: 1988-12-25,
                description: "In 1988 the Japanese government drops an atomic bomb on Tokyo after ESP experiments on children go awry. In 2019, 31 years...",
                img: ...,
                video: ...,
                genreIds: [1, 2, 8],
                runtime: 2h 5m,
                rating: 8.1
            },
            2: {
                id: 2,
                title: "Spirited Away",
                year: 2002-08-31,
                description: "In this animated feature by noted Japanese director Hayao Miyazaki, 10-year-old Chihiro and her parents stumble upon a seemingly abandoned amusement park...",
                img: ...,
                video: ...,
                genreIds: [3, 4],
                runtime: 2h 5m,
                rating: 8.5
            }
        },
        genres: {
            3: {
                id: 3,
                name: "family",
                moviesId: [2, 3, 8, 9, 10, 12]
            },
            5: {
                id: 5,
                name: "sci-fi",
                moviesId: [1, 4, 5, 6, 7, 11]
            },
            8: {
                id: 8,
                name: "mature",
                moviesId: [1, 4, 5, 6, 7, 11, 13]
            }

        },
        user: {
            2: {
                id: 2,
                username: "hellodeary48",
                profileIds: [3, 7]
            }
        },
        profiles (BONUS): {
            11: {
                id: 2,
                name: "Brock",
                watchedMoviesId: [2, 4, 8, 9, 14],
            },
            12: {
                id: 12,
                name: "Brock's Evil Twin",
                watchedMoviesId: [1, 6, 7, 11, 13],
            }
        }
    },
    ui: {
        loading: true / false
    },
    session: {
        currentUserId: 2,
        currentProfileId: 11
    },
    errors: {
        videoLoad: ["Video failed to load"],
        login: ["Invalid username / password"]
    }
}
```
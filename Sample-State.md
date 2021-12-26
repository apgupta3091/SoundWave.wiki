# Sample State

``` 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "helloworld",
                email: "helloworld@gmail.com"

            },
            2: {
                id: 2,
                username: "johncena",
                email: "johncena@gmail.com"
            },
            3: {
                id: 3,
                username: "user3",
                email: "user3@gmail.com
            }
        },
        songs: {
            1: {
                id: 1,
                title: "Hello World",
                userId: 1
            },
            2: {
                id: 2,
                title: "Duck Song",
                userId: 2
            },
            3: {
                id: 3,
                title: "California",
                userId: 3
            }
        },
        comments: {
            1: {
                id: 1,
                content: "Best Song!"
                commenterId: 1,
                trackId: 1
            },
            2: {
                id: 2,
                content: "This beat goes hard!"
                commenterId: 2,
                trackId: 2
            },
            3: {
                id: 3,
                content: "Love this song!",
                commenterId: 3,
                trackId: 3
            }
        }
    },
    ui: {
        loading: false,
        continuousPlayer: true
    }
    session: {
        currentUserId: 1
    },
    errors: {
        login: ["Incorrect login credentials, try again."],
        songForm: ["Title cannot be blank."],
        comment: ["Comment cannot be empty."]
    }
}
```
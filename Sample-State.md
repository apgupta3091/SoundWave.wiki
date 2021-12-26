# Sample State

``` 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "helloworld",
                email: "helloworld@gmail.com",
                profilePic: 'somepath/hello.png'

            },
            2: {
                id: 2,
                username: "johncena",
                email: "johncena@gmail.com",
                profilePic: 'somepath/jon.png'
            },
            3: {
                id: 3,
                username: "user3",
                email: "user3@gmail.com,
                profilePic: 'somepath/hello.png'
            }
        },
        songs: {
            1: {
                id: 1,
                title: "Hello World",
                userId: 1,
                songPic: 'somepath/world.png'
            },
            2: {
                id: 2,
                title: "Duck Song",
                userId: 2,
                songPic: 'somepath/duck.png'
            },
            3: {
                id: 3,
                title: "California",
                userId: 3,
                songPic: 'somepath/cali.png'
            }
        },
        comments: {
            1: {
                id: 1,
                content: "Best Song!"
                userId: 1,
                songId: 1
            },
            2: {
                id: 2,
                content: "This beat goes hard!"
                userId: 2,
                songId: 2
            },
            3: {
                id: 3,
                content: "Love this song!",
                userId: 3,
                songId: 3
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
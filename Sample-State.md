``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "frodo",
                email: "frodo@baggins.com",
                f_name: "Frodo",
                l_name: "Baggins",
                profile_pic: "https://vignette.wikia.nocookie.net/lotr/images/f/f0/Frodo_Baggins.jpg",
                bio: "Hobbit and Ring-bearer",
            },
            2: {
                id: 2,
                username: "samwise",
                email: "samwise@gamgee.com",
                f_name: "Samwise",
                l_name: "Gamgee",
                profile_pic: "https://vignette.wikia.nocookie.net/lotr/images/0/0f/Samwise_Gamgee.jpg",
                bio: "Hobbit and loyal companion",
            }
        },
        stories: {
            1: {
                id: 1,
                title: "Frodo's Journey to Mount Doom",
                story: "Frodo Baggins, a hobbit from the Shire, sets out on a quest...",
                created_at: "2023-01-01 12:00:00"
              },
            2: {
                id: 2,
                title: "The Battle of Helm's Deep",
                story: "The people of Rohan, led by King Théoden...",
                created_at: "2023-12-02 15:00:00"
              }
        },
        comments: {
            1: {
                id: 1,
                comment: "This is a great story, I really enjoyed it!",
                created_at: "2023-12-02 12:00:00"
            },
            2: {
                id: 2,
                comment: "I can't wait to read more stories like this! Well done.",
                created_at: "2023-12-02 15:00:00"
            }
        },
        photos: {
            1: {
                id: 1,
                url: "https://vignette.wikia.nocookie.net/lotr/images/6/68/Middle-earth_map.jpg",
                caption: "A map of middle-earth",
                credit: "Bilbo Baggins"
                created_at: "2023-12-01 12:00:20"
            }
        },
        claps: {
            1: {
                id: 1,
                user_id: 2,
                story_id: 1
                created_at: 2023-12-01 12:00:20
            }
        },
        tags: {
            1: {
                id: 1,
                name: "battles"
            },
            2: {
                id: 2,
                name: "quests"
            }
        },
        storyTags: {
            1: {
                id: 1,
                story_id: 2,
                tag_id: 1
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        storyForm: ["Story cannot be blank"],
    },
    session: { currentUserId: 1 }
}
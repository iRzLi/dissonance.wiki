    {
        entities: {
            servers: {
                3: {
                    id: 3,
                    name: "coding",
                    channel_ids: [23,27,34], 
                    user_ids: [11,22,23,34],

                },
                4: {
                    id: 4,
                    name: "cooking",
                    channel_ids: [26],
                    user_ids: [1,2,22,33],
                },
            },
            channels: {
                23: {
                    id: 23,
                    post_ids: [22,23,34,135,232],
                },
                26: {
                    id: 26,
                    post_ids: [24,45,46,51,54],
                },
            },
            posts: {
                22: {
                    id: 22,
                    user_id: 1,
                    post: "Hey there",
                    channel_id: 23,
                }
                23: {
                    id: 23,
                    user_id: 1,
                    post: "Try this",
                    channel_id: 23,
                }
                24: {
                    id: 24,
                    user_id: 1,
                    post: "Hey anyone there?",
                    channel_id: 26,
                }
            },
            users: {
                1: {
                    id: 1,
                    username: "testuser",
                    username_number: 2334,
                    server_ids: [1,2,3],
                }
                2: {
                    id: 2,
                    username: "John",
                    username_number: 435,
                    server_ids: [1,2,3],
                }
            },
        },
    }
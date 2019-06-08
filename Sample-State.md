    {
        entities: {
            servers: {
                3: {
                    id: 3,
                    name: "coding",
                    room_ids: [23,27,34], 
                    user_ids: [11,22,23,34],
                    admin_id: 1,
                    join_link: "dsfjhkKDShsdff",
                    public: false,

                },
                4: {
                    id: 4,
                    name: "cooking",
                    room_ids: [26],
                    user_ids: [1,2,22,33],
                    admin_id: 2,
                    join_link: "Kzny6KDShsdfas",
                    public: false,
                },
            },
            rooms: {
                23: {
                    id: 23,
                    name: "general",
                    message_ids: [22,23,34,135,232],
                },
                26: {
                    id: 26,
                    name: "candy",
                    message_ids: [24,45,46,51,54],
                },
            },
            messages: {
                22: {
                    id: 22,
                    user_id: 1,
                    body: "Hey there",
                    room_id: 23,
                    created_at: Thu May 23 2019 22:42:21 GMT-0400 (Eastern Daylight Time),
                    updated_at: Thu May 23 2019 22:42:21 GMT-0400 (Eastern Daylight Time),
                }
                23: {
                    id: 23,
                    user_id: 1,
                    post: "Try this",
                    room_id: 26,
                    created_at: Thu May 23 2019 22:42:21 GMT-0400 (Eastern Daylight Time),
                    updated_at: Thu May 23 2019 22:42:21 GMT-0400 (Eastern Daylight Time),
                }
                24: {
                    id: 24,
                    user_id: 1,
                    post: "Hey anyone there?",
                    room_id: 26,
                    created_at: Thu May 23 2019 22:42:23 GMT-0400 (Eastern Daylight Time),
                    updated_at: Fri May 24 2019 22:42:21 GMT-0400 (Eastern Daylight Time),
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
        errors: {
                session: [],
                server: ["Invalid link"],
        },
        session: {
                id: 4,
        },
        ui: {
            modal: null,
        },
    }
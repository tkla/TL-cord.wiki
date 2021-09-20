    {
        entities: {
            servers: {
                byId: {
                    1: {
                        id: 1,
                        name: "League of Legends",
                        authorId: 64,
                        allUsers: [5, 10, 64],
                        allChannels: [1, 2],
                    },
                    2: {
                        id: 3,
                        name: "Hololive"
                        authorId: 5,
                        allUsers: [5, 64],
                        allChannels: [3, 4],
                    }
                },
                allIds :[1, 2]
            },
                 
            channels: {
                byId:{
                    1: {
                        id: 1,
                        serverId: 1,
                        name: "General Chat",
                        authorId : 64,
                        comments: [1,2],
                        isVoice: false 
                    }
                    
                    2: {
                        id: 2,
                        serverId: 1,
                        name: "League Voice Chat",
                        authorId : 5,
                        comments: [],
                        isVoice: true 
                    }
                }
                allIds: [1, 2, 3, 4]
            }




        },
        ui: {
        loading: true/false,
        modal: true/false
        },
        errors: {
        login: ["Incorrect username/password combination"],
        access: ["You do not have permission to do that. Please contact your server admin."]
        },
        session: { currentUserId: 64 }
    }
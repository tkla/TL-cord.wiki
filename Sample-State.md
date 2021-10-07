    {
      entities: {
         servers: {
                  1: {
                     id: 1,
                     name: "League of Legends",
                     author_id: 64,
                     allUsers: [5, 10, 64],
                     allChannels: [1, 2],
                  },
                  2: {
                     id: 2,
                     name: "Hololive"
                     author_id: 5,
                     allUsers: [5, 64],
                     allChannels: [3],
                  }
         },
            
         channels: {
                  1: {
                     id: 1,
                     server_id: 1,
                     name: "General Chat",
                     author_id: 64,
                     posts: [1, 2],
                     voice_channel: false,
                     currentUsers: []
                  },
                  2: {
                     id: 2,
                     server_id: 1,
                     name: "League Voice Chat",
                     author_id: 5,
                     posts: [],
                     voice_channel: true,
                     currentUsers: [5, 10]
                  },
                  3: {
                     id: 3,
                     server_id: 2,
                     name: "General Chat",
                     author_id: 64,
                     posts: [3],
                     voice_channel: false,
                     currentUsers: []
                  }
         },
         
         posts: {
            byId:{
                  1: {
                     id: 1,
                     channel_id: 1,
                     author_id: 5,
                     parent_id: null,
                     body: "You are wrong and here is my 17 page thesis on AD Sona..."
                  },
                  2: {
                     id: 2,
                     channel_id: 1,
                     author_id: 10,
                     parent_id: 1,
                     body: "Amazing brother, I was wrong after all."
                  },
                  3: {
                     id: 3,
                     channel_id: 3,
                     author_id: 64,
                     parent_id: null,
                     body:  "Glasses are really versatile. First, you can have glasses-wearing girls take them off and suddenly become beautiful, 
                              or have girls wearing glasses flashing those cute grins, or have girls stealing the protagonist's glasses and putting them on like, 
                              "Haha, got your glasses!' That's just way too cute! Also, boys with glasses! 
                              I really like when their glasses have that suspicious looking gleam, 
                              and it's amazing how it can look really cool or just be a joke. I really like how it can fulfill all those abstract needs. 
                              Being able to switch up the styles and colors of glasses based on your mood is a lot of fun too! 
                              It's actually so much fun! You have those half rim glasses, or the thick frame glasses, everything! 
                              It's like you're enjoying all these kinds of glasses at a buffet. 
                              I really want Luna to try some on or Marine to try some on to replace her eyepatch. 
                              We really need glasses to become a thing in hololive and start selling them for HoloComi. 
                              Don't. You. Think. We. Really. Need. To. Officially. Give. Everyone. Glasses?"
                  },
            }
            currentChannelId: 1
         }
         
         users: {
                  5: {
                     id: 5,
                     username: "Gold5Pro#5",
                     nickname: "Diamond1Pro",
                     avatar_url: "/diamond_border.jpg",
                     allServers: [1, 2]
                  },
                  10: {
                     id: 10,
                     username: "SpeedRunMid#10",
                     nickname: "SpeedRunMid",
                     avatar_url: "/breakfast.jpg"
                     all_servers: [1]
                  },
                  64: {
                     id: 64,
                     username: "JohnSmith#64",
                     nickname: "FUBUKI_4LYFE",
                     avatar_url: "/shirakami.jpg"
                     all_servers: [2]
                  }
                  
            }
         }




      },
      
      ui: {
         modal: true/false
      },
      
      errors: {
         session: [
            "Incorrect username/password combination",
            "You do not have permission to do that. Please contact your server admin."
         ]
      },
      session: { currentUserId: 64 }
    }
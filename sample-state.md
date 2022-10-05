```
{
  entities: {

    users: {
      1: {
        id: 1,
        username: "Avisek",
        tag: "0000",
        email: "avisek@gmail.com",
      },
      2: {
        id: 2,
        username: "Av1sek",
        tag: "0000",
        email: "av1sek@gmail.com",
      },
      3: {
        id: 3,
        username: "kesivA",
        tag: "0839",
        email: "kesivA@gmail.com",
      }
    },
 
    messages: {
        1: {
           id: 1, 
           userId: 1,
           content: "Hello!"
        },
        2: {
           id: 2, 
           userId: 2,
           content: "Hey whats up Avisek"
        }
    },
     servers: {
        1: {
           id: 1, 
           owner_id: 1,
           user_id: [1,2,3]
        }
     },
     channels: {
        1: {
           id: 1, 
           name: "general",
           server_id: 1,
           user_id: [1,2,3]
        }
     }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Invalid username/email already exists", "Invalid username/email/password, incorrect format"]
  },
  session: { currentUserId: 1 }
}
```
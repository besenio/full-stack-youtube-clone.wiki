```Javascript
{
    entities: {
      users: {
        1: {
          id: 1,
          username: "mccallister",
          email: "kmccallister@email.com"
        },
        2: {
          id: 2,
          username: "malone",
          email: "kmalone@email.com"
        },
        3: {
          id: 3,
          username: "durant",
          email: "kdurant@email.com"
        }
      },
      videos: {
        1: {
          id: 1,
          title: "Home Alone",
          description: "Keep the change, ya flithy animals."
        },
        2: {
          id: 2,
          title: "How to Make Chili",
          description: "The trick is to undercook the onions.",
        }
        3: {
            id: 3,
            title: "2014 MVP Acceptance Speech",
            description: "You're the real MVP..."
        }
      },
      comments: {
        1: {
          id: 1,
          video_id: 1,
          body: "I'm eating junk and watching rubbish!",
        },
        2: {
          id: 2,
          video_id: 2,
          body: "Everybody is going to get to know each other in the pot!",
        },
        3: {
          id: 3,
          video_id: 3,
          body: "MVP! MVP! MVP!",
        },
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Username and password don't match, please try again."]
    },
    session: {
      currentUserId: 1
    }
  }
```
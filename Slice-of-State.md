```js
{
  entities: {
    channels: {
      1: {
        id: 1,
        name: "Ravenclaw House",
        directMessageChannel: "false",
        author_id: 1,
      },
      2: {
        id: 2,
        name: "Winterfell",
        directMessageChannel: "false",
        author_id: 2,
      },
      3: {
        id: 3,
        name: undefined,
        directMessageChannel: "true",
        author_id: 2,
      }
    }
    messages: {
      1: {
        id: 1,
        body: "I solemnly swear I am up to no good",
        authorId: 5,
        channelId: 1,
      },
      2: {
        id: 2,
        body: "Hallows, not Horcruxes",
        authorId: 25,
        channelId: 1,
      },
      3: {
        id: 3,
        body: "Winter is coming",
        authorId: 25,
        channelId: 2,
      },
      4: {
        id: 4,
        body: "Promise me, Ned",
        authorId: 11,
        channelId: 2,
      },
      5: {
        id: 5,
        body: "Are we still on for underwater basket weaving?",
        authorId: 25,
        channelId: 3,
      }
    },
    users: {
      1: {
        id: 1,
        username: "Goose",       
      },
      2: {
        id: 2,
        username: "Maverick",
      }
    }
  },
    subscriptions: {
      1: {
        userId: 1,
        channelId: 1,       
      },
      2: {
        userId: 2,
        channelId: 1,       
      },
      3: {
        userId: 1,
        channelId: 2,       
      },
      4: {
        userId: 2,
        channelId: 3,       
      },
    }
  },
  ui: {
    loading: false
  },
  errors: {
    message: ["Message body can't be blank"],
  },
  session: { currentUserId: 2 }
}
```
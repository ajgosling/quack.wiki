```js
{
  entities: {
    channels: {
      1: {
        id: 1,
        title: "Ravenclaw House",
        directMessageChannel: "false",
        creatorId: 1,
        members: [1, 2, 3]
      },
      2: {
        id: 2,
        title: "Winterfell",
        directMessageChannel: "false",
        creatorId: 2,
        members: [2, 3]
      },
      3: {
        id: 3,
        title: undefined,
        directMessageChannel: "true",
        creatorId: 2,
        members: [1, 2]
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
  ui: {
    loading: false
  },
  errors: {
    message: ["Message body can't be blank"],
  },
  session: { currentUserId: 2 }
}
```
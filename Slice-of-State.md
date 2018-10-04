```js
{
  entities: {
    channels: {
      1: {
        id: 1,
        name: "Ravenclaw House",
        direct_message_channel: "false",
        author_id: 1,
      },
      2: {
        id: 2,
        name: "Winterfell",
        direct_message_channel: "false",
        author_id: 2,
      },
      3: {
        id: 3,
        name: undefined,
        direct_message_channel: "true",
        author_id: 2,
      }
    }
    messages: {
      1: {
        id: 1,
        body: "I solemnly swear I am up to no good",
        author_id: 5,
        channel_id: 1,
      },
      2: {
        id: 2,
        body: "Hallows, not Horcruxes",
        author_id: 25,
        channel_id: 1,
      },
      3: {
        id: 3,
        body: "Winter is coming",
        author_id: 25,
        channel_id: 2,
      },
      4: {
        id: 4,
        body: "Promise me, Ned",
        author_id: 11,
        channel_id: 2,
      },
      5: {
        id: 5,
        body: "Are we still on for underwater basket weaving?",
        author_id: 25,
        channel_id: 3,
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
        user_id: 1,
        channel_id: 1,       
      },
      2: {
        user_id: 2,
        channel_id: 1,       
      },
      3: {
        user_id: 1,
        channel_id: 2,       
      },
      4: {
        user_id: 2,
        channel_id: 3,       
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
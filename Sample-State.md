``` javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        postBody: "this is a blog post",
        authorId: 5,
      },
      2: {
        id: 2,
        postBody: "this is a second blog post",
        authorId: 6,
      }
    },
    users: {
      5: {
        id: 5,
        username: "boba",
        authoredPostIds: [1],        
      },
      6: {
        id: 6,
        username: "mochi",
        authoredPostIds: [2],        
      }
    },
    likes: {
      10: {
        likerId: 2,
        postId: 1
      },
      11: {
        likerId: 1,
        postId: 2
      }
    },
    reblogs: {
      1: {
        rebloggerId: 2,
        postId: 1
      },
      2: {
        rebloggerId: 1,
        postId: 2
      }
    },
    follows: {
      20: {
        followerId: 2,
        followedId: 1
      },
      30: {
        followerId: 1,
        followedId: 2
      }
    },
    notes: {
      1: {
        noteBody: 2,
        noteWriterId: 1,
        postId: 2
      }
    },
    messages: {
      1: {
        messageBody: 2,
        messageWriterId: 1,
        messageReceiverId: 1,
        anonymous: 'false'
      }
    },
    tags: {
      1: {
        tagBody: 2,
        taggerId: 1,
        postId: 1
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```
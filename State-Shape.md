```js
{
entities: {
  users: {
    101: {
      id: 101,
      username: 'Chris',
      email: chris@aa.com,
      profile photo: http://url.com
      }
    102: {
      id: 102,
      username: 'Maggie',
      email: maggie@aa.com,
      profile photo: http://url.com
      }
    103: {
      id: 103,
      username: 'Sharon',
      email: Sharon@aa.com
      profile photo: http://url.com
      }
  },
  posts: {
    1: {
      id: 1,
      title: 'Golden Hour',
      body: 'A Beautiful Sunset',
      userId: 103,
    },
    2: {
      id: 2,
      title: 'Racing at the Indy 500',
      userId: 102,
    }
  },
  comments: {
    1: {
      id: 1,
      postId: 1,
      body: 'Nice Sunset',
      parentCommentId: 102,
      userId: 103
    },
    2: {
      id: 2,
      postId: 2,
      body: 'Fast ride',
      parentCommentId: 103,
      userId: 103
    },
 follows: {
    1: {
    	id: 1,
      followersId: [101, 102],
      followedUserId: 103,
    },
     2: {
    	id: 2,
      followersId: 103,
      followedUserId: 101,
    }
  }
},
  likes: {
    1: {
    	id: 1,
      userId: [103, 102],
      postId: 2,
    },
    2: {
    	id: 2,
      userId: [101, 103],
      postId: 1
    },
},
ui: {
    loading: true/false,
    modal: cancel upload,
  },
  errors: {
    session_errors: ["Incorrect username or password"], ["Username has already been taken"], ["Password is too short (minimum is 6 characters)"]
    post: ["Title can't be blank"],
  },
  session: { currentUserId: 103 }
}
```
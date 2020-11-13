```
{
  entities: {
    users: {
      1: {
        username: 'Italo',
        email: 'italo@mail.com'
      }
    },
    albums: {
      1: {
        id: 1,
        name: 'cars',
        description: 'recently started shooting cars and these are my best shots',
        userId: 1
      },
      2: {
        id: 2,
        name: 'headshots',
        description: 'headshot samples',
        userId: 1
      }
    },
    photos: {
      1: {
        id: 1,
        description: 'Red Ferrari 458',
        albumId: 1,
        userId: 1
      },
      2: {
        id: 2,
        description: 'bokeh example',
        albumId: 2,
        userId: 1
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ['Incorrect username or password'],
    albumForm: ['Album name cannot be blank']
  },
  session: {
    currentUserId: 1
  }
}
```
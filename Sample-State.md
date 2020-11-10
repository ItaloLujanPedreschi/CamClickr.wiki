```
{
  entities: {
    albums: {
      1: {
        id: 1,
        name: 'cars',
        url: 'albums/cars',
        description: 'recently started shooting cars and these are my best shots',
        userId: 1
      },
      2: {
        id: 2,
        name: 'headshots',
        url: 'albums/headshots',
        description: 'headshot samples',
        userId: 1
      }
    },
    photos: {
      1: {
        id: 1,
        url: 'photos/ferrari.raw',
        description: 'Red Ferrari 458',
        albumId: 1,
        userId: 1
      },
      2: {
        id: 2,
        url: 'photos/bokeh.raw',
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
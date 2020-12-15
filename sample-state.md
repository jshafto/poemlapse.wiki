# State shape
```javascript
{
  entities: {
    drafts: {
      activeDraft: {
        beginning: 'Shall I compare thee to a summer\'s day?',
        changes: '[{"inserted":"","front":0,"end":0,"t":"2020-11-24T00:15:47.744Z"},]',
        date_created: 'Tue, 24 Nov 2020 00:15:47 GMT',
        date_updated: 'Tue, 24 Nov 2020 00:20:12 GMT',
        id: 23,
        published: false,
        title: 'My Poem',
        user_id: 1
      },
      byId: {
        '5': {
          beginning: 'I was going to write a poem\nbut I took a nap instead.',
          date_created: 'Tue, 17 Nov 2020 04:27:55 GMT',
          date_updated: 'Tue, 17 Nov 2020 04:28:28 GMT',
          id: 5,
          published: true,
          title: 'poem',
          user_id: 1
        },
      }
      fetching: null
    },
    works: {
      byId: {
        '5': {
          beginning: 'I was going to write a poem\nbut I took a nap instead.',
          dateCreated: 'Tue, 17 Nov 2020 04:27:55 GMT',
          datePublished: 'Tue, 17 Nov 2020 04:29:42 GMT',
          dateUpdated: 'Tue, 17 Nov 2020 04:28:28 GMT',
          displayName: 'Poet Demo',
          draftId: 5,
          firstName: 'Poet',
          id: 5,
          lastName: 'Demo',
          title: 'poem',
          userId: 1
        },
      },
      activeWork: {
        beginning: 'This...is...a\nPoem.\n\nBelieve it. \n\nOr not. ',
        changes: [
          {
            inserted: '',
            front: 0,
            end: 0,
            t: '2020-11-17T21:24:30.812Z'
          },
        ],
        dateCreated: 'Tue, 17 Nov 2020 21:24:30 GMT',
        datePublished: 'Tue, 17 Nov 2020 21:29:35 GMT',
        dateUpdated: 'Tue, 17 Nov 2020 21:25:58 GMT',
        displayName: 'Poet Demo',
        draftId: 11,
        firstName: 'Poet',
        id: 6,
        lastName: 'Demo',
        saved: false,
        title: 'A poem...',
        userId: 1
    },
    authors: {
      activeAuthor: {
        bio: 'I really love poetry!',
        firstName: 'Poet',
        lastName: 'Demo',
        username: 'demo',
        displayName: 'Poet Demo'
      }
    },
    saved: {
      byId: {
        '1': {
          beginning: 'I\'m Nobody! Who are you?\nAre you—Nobody—too?\nThen there\'s a pair of us!\nDon\'t tell! they\'d advertise—you know!\n\nHow dreary—to be—Somebody!\nHow public—like a Frog!\nTo tell one\'s name—the livelong June—\nTo an admiring Bog!\'\n',
          changes: '[{"inserted":"","front":0,"end":0,"t":"2020-11-14T02:20:52.280Z"}]',
          dateCreated: 'Sat, 14 Nov 2020 02:20:52 GMT',
          datePublished: 'Tue, 17 Nov 2020 04:27:05 GMT',
          dateUpdated: 'Sat, 14 Nov 2020 02:57:25 GMT',
          displayName: 'Emily Dickinson',
          draftId: 1,
          firstName: 'Emily',
          id: 1,
          lastName: 'Dickinson',
          saved: false,
          title: 'I\'m Nobody! Who are you?',
          userId: 2
        },
      },
    },
  },
  authentication: {
    email: "demo@poems.poem",
    username: "demo",
    id: 118,
  },
  csrf: '<csrf token>',
  ui: {
    autosaved: true,
  },
  errors: {
    load: 'Draft not found'
  }
}
```
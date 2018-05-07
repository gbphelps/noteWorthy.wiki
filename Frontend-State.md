Current User
* id
* email
* session_token
* propic_url
* notebook_ids (array)

Notebooks
* user_id
* shortcut: boolean
* shared: boolean
* default: boolean

Notes
* notebook_id
* author_id
* title
* body
* shortcut: boolean
* timestamps
* shared: boolean
* tag_ids (array)
* historical_state_ids (array)

Tags 
* title
* tagged_note_ids (array)


# Sample State
```js
{
   session: {
      user: {
         id: 1,
         email: 'gbphelps2@gmail.com',
         session_token: 'STRING',
         propic_url: 'URL',
         notebook_ids: [1]
      }
   },
   entities: {
      notebooks: {
         1: {
            id: 1,
            shortcut: false,
            shared: false,
            default: false
         },
         2: {
            id: 1,
            shortcut: false,
            shared: false,
            default: false
         }
      },
      notes: {
         1: {
            id: 1,
            notebook_id: 1,
            author_id: 1,
            shortcut: false,
            title: '...',
            body: '...',
         }
      },
      tags: {
         1: {
            title: 'tag',
            tag_ids: [1,2]
         }
      }
   }
}
```
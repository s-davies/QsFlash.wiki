# Sample State

```javascript...
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "test user1",
        email: "test@gmail.com",
        accountType: "teacher",
        statusLevel: "plus",
        nightMode: false,
        schoolId: 1        
      }
    },
    decks: {
      1: {
        id: 1,
        title: "test set 1",
        description: "a test set",
        visibility: "certain classes",
        editability: "just me",
        ownerId: 1,
        createdAt: 20190906120001,
        updatedAt: 20190907120001       
      }
    },
    deckStudies: {
      1: {
        id: 1,
        progress: 10,
        deckId: 1,
        studierId: 1,       
      }
    },
    ratings: {
      1: {
        id: 1,
        value: 5,
        raterId: 1,
        deckId: 1     
      }
    },
    cards: {
      1: {
        id: 1,
        term: "test card 1",
        definition: "this is a test term",
        order: 1,
        deckId: 1
      }
    },
    cardStudies: {
      1: {
        id: 1,
        correctnessCount: -1,
        masteryCount: 1,
        cardId: 1,
        studierId: 1,       
      }
    },
    cardStars: {
      1: {
        id: 1,
        starred: true,
        cardId: 1,
        studierId: 1,       
      }
    },
    folders: {
      1: {
        id: 1,
        name: "Biology 101",
        description: "study sets for biology",
        ownerId: 1     
      }
    },
    folder_sets: {
      1: {
        id: 1,
        deckId: 1,
        folderId: 1    
      }
    },
    classes: {
      1: {
        id: 1,
        name: "Mr. Random's Chemistry Class",
        description: "Teaching the basics of chemistry",
        memberModeration: false,
        ownerId: 1,
        joinLink: "http://qsflash.com/sajfn20adsf       
      }
    },
    class_memberships: {
      1: {
        id: 1,
        memberId: 1,
        classId: 1      
      }
    },
    schools: {
      1: {
        id: 1,
        name: "Test School",
        city: "Nowhere",
        state: "Alaska",
        country: "United States"       
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    deckForm: ["Sets must have at least two cards"],
    cardForm: ["Term cannot be blank"],
    folderForm: ["Title cannot be blank"],
    classForm: ["Class name cannot be blank"],
    schoolForm: ["City cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```
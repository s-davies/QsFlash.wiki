# Sample State

```javascript...
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "test_user1",
        email: "test@gmail.com",
        accountType: "teacher",
        statusLevel: "plus",
        nightMode: false,
        schoolId: 1        
      }
    },
    sets: {
      1: {
        id: 1,
        title: "test_set_1",
        description: "a test set",
        visibility: "certain classes",
        editability: "just me",
        progress: 10,
        ownerId: 1,
        createdAt: 20190906120001,
        updatedAt: 20190907120001       
      }
    },
    ratings: {
      1: {
        id: 1,
        raterId: 1,
        setId: 1,
        value: 5     
      }
    },
    cards: {
      1: {
        id: 1,
        term: "test_card_1",
        definition: "this is a test term",
        order: 1,
        starred: true,
        correctnessCount: -1,
        setId: 1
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
        setId: 1,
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
    setForm: ["Sets must have at least two cards"],
    cardForm: ["Term cannot be blank"],
    folderForm: ["Title cannot be blank"],
    classForm: ["Class name cannot be blank"],
    schoolForm: ["City cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```
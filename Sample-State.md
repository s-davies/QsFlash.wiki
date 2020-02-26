# Sample State (Work in Progress)

```javascript...
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "test_user1",
        email: "test@gmail.com",
        account_type: "teacher",
        status_level: "plus",
        night_mode: false,
        school_id: 1        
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
        created_at: 20190906120001,
        updated_at: 20190907120001       
      }
    },
    ratings: {
      1: {
        id: 1,
        rater_id: 1,
        set_id: 1,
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
        correctness_count: -1,
        set_id: 1
      }
    },
    folders: {
      1: {
        id: 1,
        name: "Biology 101",
        description: "study sets for biology",
        owner_id: 1     
      }
    },
    folder_sets: {
      1: {
        id: 1,
        set_id: 1,
        folder_id: 1    
      }
    },
    classes: {
      1: {
        id: 1,
        name: "Mr. Random's Chemistry Class",
        description: "Teaching the basics of chemistry",
        member_moderation: false,
        owner_id: 1,
        join_link: "http://qsflash.com/sajfn20adsf       
      }
    },
    class_members: {
      1: {
        id: 1,
        member_id: 1,
        class_id: 1      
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
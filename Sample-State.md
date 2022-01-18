```javascript
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "Nice campsite and was very clean.",
        star_rating: 5,
        author_id: 8,
        spot_id: 3
      },
      2: {
        id: 2,
        body: "The whole place was very loud. Not the greatest stay",
        star_rating: 2,
        author_id: 4,
        spot_id: 6
      },
      3: {
        id: 3,
        body: "Finally, a great campsite. We had a great weekend."
        star_rating: 5,
        author_id: 4,
        spot_id: 3
      }
    },
    users: {
      4: {
        id: 4,
        email: "evergreencamper@gmail.com"
      },
      8: {
        id: 8,
        email: "hike4fun@yahoo.com"
      }
    },
    spots: {
      3: {
        id: 3,
        description: "Large site for 2 to 3 tents. Shaded by many tall evergreen trees and close to bathrooms and recreation areas.",
        amenities: "Water, electric, fire pit, picnic table",
        type: "tent",
        img_url: "https://www.rei.com/media/3ee1090b-fb1d-406e-9ba7-9bc5b0cec97d?size=784x588",
        rating: 5,
        reviewer_id: [1, 3]
      },
      6: {
        id: 6,
        description: "Cozy campsite. Close to neighbors in this tight community of campers",
        amenities: "Water, electric, fire pit, picnic table",
        type: "tent",
        img_url: "https://target.scene7.com/is/image/Target/GUEST_8545837b-a3f0-4b9c-81b1-9bc76e889b03?wid=325&hei=325&qlt=80&fmt=webp",
        rating: 2,
        reviewer_id: [2]
      }
     },
     bookings: {
       1: {
         id: 1,
         user_id: 1,
         spot_id: 3
       },
       2: {
         id: 2,
         user_id: 2,
         spot_id: 6
       },
       3: {
         id: 3,
         user_id: 3,
         spot_id: 3
       }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"]
  },
  session: {currentUserId: 3} 
}
```
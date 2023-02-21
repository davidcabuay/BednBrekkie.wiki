```
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Christopher",
        lastName: "Madsen",
        email: "cmadbro@yahoo.com
      },
      2: {
        id: 2,
        firstName: "Michaelangelo",
        lastName: "Bocanegra",
        email: "mibo@hotmail.com"
      },
      3: {
        id: 3,
        firstName: "Paulie",
        lastName: "Cheasty",
        email: "paupaucheasty@gmail.com"
      }
    },
    listings: {
      9: {
        id: 9,
        hostId: 7,
        price: $503,
        title: 'Rosy Cozy Home',
        description: '2 bedroom 2 bath apartment with an amazing view'
        address: 844 Mission St,       
        city: San Francisco,
        numOfGuests: 4,
        numOfBedrooms: 2,   
        numOfBeds: 2,
        numOfBaths: 2, 
      },
      11: {
        id: 11,
        hostId: 24,
        price: $380,
        title: 'Sleep by the Ocean',
        description: '5 bedroom home for surfers or party people'
        address: 123 Wavy St,       
        city: Pacifica,
        numOfGuests: 10,
        numOfBedrooms: 5,   
        numOfBeds: 7,
        numOfBaths: 6, 
      }
    },
    reservations: {
      11: {
        id: 11,
        bookerId: 1,
        listingId: 33,
        checkIn: 2023/01/01,
        checkOut: 2023/01/04,
        numOfGuests: 2,       
      },
      25: {
        id: 25,
        bookerId: 23,
        listingId: 16,
        checkIn: 2023/02/01,
        checkOut: 2023/02/14,
        numOfGuests: 6,
      }
    },
    reviews: {
        1: {
           id: 1, 
           authorId: 2,
           listingId: 1,
           review: 'This place was meh..'
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
```
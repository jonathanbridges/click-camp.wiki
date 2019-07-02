```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "outdoorsman92",
      },
      26: {
        id: 26,
        username: "ukelelelover",
      }
    },
    listings: {
      1: {
        id: 1,
        hostId: 5,
        name: "Just Handle Creek Farm",
        description: "Pitch your tent in our private, spacious campground of meadows and forest...",
        cost: 45,
      },
      2: {
        id: 2,
        hostId: 16,
        name: "Napa River View Walk-in",
        description: "It's early Fall, so its a little coolish or warmish here at the Mare Island Preserve...",
        cost: 55,
      },
      3: {
        id: 3,
        hostId: 9,
        name: "Vista History Garden Yurt",
        description: "Fallat the Preserve means cool evenings and nights, yet likely warm and even hot days...",
        cost: 125,
      }
    },
    locations: {
      1: {
        id: 11,
        listingId: 3,
        lat: -124.2145,
        long: 52.0210,
      },
      2: {
        id: 26,
        listingId: 1,
        lat: -124.2145,
        long: 52.0210,
      }
    },
    categories: {
      1: {
        id: 1,
        category: "campsite"
      }
      2: {
        id: 2,
        category: "lodging"
      }
    },
    category_listings: {
      1: {
        id: 1,
        listing_id: 1,
        category_id: 1
      }
      2: {
        id: 2,
        listing_id: 1,
        category_id: 2
      }
    },
    reservations: {
      1: {
        camperId: 11,
        listingId: 3,
        confirmed: true,
        checkIn: 2019-08-01,
        checkOut: 2019-08-08
      },
      2: {
        camperId: 26,
        listingId: 1,
        confirmed: false,
        checkIn: 2019-07-28,
        checkOut: 2019-08-01
      },
    }
    reviews: {
      1: {
        reviewerId: 32,
        listingId: 1,
        text: "Had a great time at Jughandle! Perfect location and our host was very responsive...",
        recommends: true   
      },
      2: {
        reviewerId: 12,
        listingId: 14,
        text: "A+ campsite! Reasonable privacy, good prices, and on-site campwood. Great location on...",
        recommends: true    
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reservationForm: ["Two nights minimum stay. Please select a new date range!"]
  },
  session: { currentUserId: 26 }
}
```
```{ entities: 
  { 
   users: { 1: 
             { id: 1, 
               first_name: "Bryan", 
               last_name: "Fowler", 
               email: "fake@gmail.com", 
               phone: "860-123-1234", 
               picture_ids: [1,2,4],
             }
           },
           
   rooms: { 25: 
            { id: 25,
              host_id: 30,
              title: 'Beach house',
              address: "123 Sand Dollar way",
              price: '$200’,
              bedrooms: 6,
              beds: 10,
              baths: 2,
              max_guests: 5,
              minimum_stay: 2,
              cancellation: "flexible",
              description: "This home is a beautiful 14th century beach house with
              with views of the gorgeous long island sound"
              amenities: {
                 kitchen: true,
                 wifi: false,
                 washer: true, 
                 dryer: false,
                 gym: false,
                 hot_tub: true
              },
              booking_ids: [1, 2, 3, 4, 5, 6]
              review_ids: [1, 2, 3, 4, 5, 6]
              picture_ids: [5,7,12,14]
            }
        },

    bookings: { 5: 
            { id: 5,
              start_date: '02/13/17',
              end_date: '02/13/17',
              user_id: 1,
              house_id: 32,
            }
        },

    reviews: { 100:
            { id: 100,
              house_id: 80,
              author_id: 4,
              timestamp: '9/3/2017'
              body: "Terrible apartment, the hot tub was too hot and the sunset 
              hurt my eyes",
              rating: 3,
              }
        },

},

  errors: { 
    booking: ["Home is not available for selected dates"] },

  session: { 
    user_id: 1, username: "bfowlz", email: "fake@gmail.com" },

  ui: { 
    login_modal: false,
    signup modal: false},
    filters: { 
      bounds: {
        north: 42.234,
        east: 72.434,
        south: 42.048,
        west: 72.893
      }
      price: {
        max_price: 200,
        min_price: 100
      }
    }
  }
}
```
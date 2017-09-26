``````
{
  entities: {
    events: {
      1: {
          id: 1,
          organizer_id: 1,
          title: "Ramen Cooking Class", 
          location: "100 Van Ness Ave, San Francisco, CA, 94100",
          state_date: "2017-10-17 4:00 PST",
          end_date: "2017-10-17 7:00 PST",
          image_url: "https://ramen.com/ramen.jpg",
          description: "Let's make ramen together!",
          event_type: "Classes",
          category: "Food & Drink",
          tickets: [1, 2]
      },
      // more events
    },
    tickets: {
      1: {
        id: 1,
        event_id: 1,
        name: "Regular"
        quantity: 20,
        price: 45
      },
      2: {
        id: 2,
        event_id: 2,
        name: "Early-bird Special",
        quantity: 5,
        price 30
      },
      // more tickets
    },
    registrations: {
      4: {
        id: 4,
        ticket_id: 1,
        num_tickets: 1,
        event_id: 1
      },
      // more registrations
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Invalid credentials"],
    eventForm: ["Event title cannot be blank"],
  },
  session: {
    currentUser: {
      id: 3,
      email: "lambyy@gmail.com",
      first_name: "Betty",
      last_name: "Lam",
      registered_events: [1],
      organized_events: [],
      bookmarked_events: [1]
    }
  }
}
``````
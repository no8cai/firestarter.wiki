```
// Redux store for datas
store = {
  // For the log-in user data information
  session: {},
  // For the spot information. This state have 3 slice of dataset.
  project: {
    //Hold information for landing page. 
    allprojects: {
      [projectId]: {
        projectData,
      },
      // These optional ordered lists are for developer to be able to store an order as data displayed.
      // developer can do this on the frontend instead of in developer's slice is state which is why it is optional.
      optionalOrderedList: [],
    },
    // singleSpot has more data that the allSpots slice. Review your API Docs for more information.
    singlerpoject:{
      projectData,
      projectImages: [imagesData],
      creator: {
        creatData,
      }
    }
    //userspots store the logged user information for the spots belong to current user.
    userprojects:{
      [spotId]: {
        spotData,
      },
    },
  },
  // Review has two separate slices for the different data responses received from API routes.
  pledge: {
    // When on a single spot, use the spot slice.
    project: {
      [pledgeId]: {
        pledgeData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
    // When on the user's reviews, use the user slice.
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
  },
};
```
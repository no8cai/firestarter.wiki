## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### 1-All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### 2-All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### 3-Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "Superman",
      "email": "john.smith@gmail.com"
    }
    ```

### 4-Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "John",
      "email": "john.smith@gmail.com",
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### 5-Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "John",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "John",
      "email": "john.smith@gmail.com",
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```


* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "name": "Name is required",
      }
    }
    ```

## PROJECTS

### 6-Get all projects

Returns all the projects.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/projects
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Projects": [
        {
          "id": 1,
          "creatorId": 1,
          "category": "Art",
          "subcategory": "Music",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "title": "App Academy",
          "imageUrl": "image.url",
          "videoUrl": "video.url",
          "fundingGoal": 30000,
          "startDate": "2022-01-10",
          "endDate": "2022-07-10",
          "description": "This sourcebook is designed for all Nightfell fans and newcomers.",
          "riskChallenges": "People may not like arts",
          "status": "not complete",
          "budget": 2000,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### 7-Get all Projects owned by the Current User

Returns all the Projects owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/projects/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Projects": [
        {
          "id": 1,
          "creatorId": 1,
          "category": "Art",
          "subcategory": "Music",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "title": "App Academy",
          "imageUrl": "image.url",
          "videoUrl": "video.url",
          "fundingGoal": 30000,
          "startDate": "2022-01-10",
          "endDate": "2022-05-04",
          "description": "This sourcebook is designed for all Nightfell fans and all newcomer",
          "riskChallenges": "People may not like arts",
          "status": "not complete",
          "budget": 2000,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### 8-Get details of a project from an id

Returns the details of a project specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/projects/:projectId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "creatorId": 1,
        "category": "Art",
        "subcategory": "Music",
        "city": "San Francisco",
        "state": "California",
        "country": "United States of America",
        "title": "App Academy",
        "imageUrl": "image.url",
        "videoUrl": "video.url",
        "fundingGoal": 30000,
        "startDate": "2022-01-10",
        "endDate": "2022-05-04",
        "description": "This sourcebook is designed for all Nightfell fans and all newcomer",
        "riskChallenges": "People may not like arts",
        "status": "not complete",
        "budget": 2000,
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-19 20:39:36",
        "projectImages": [
              {
                "id": 1,
                "url": "image url"
              },
           {
             "id": 2,
             "url": "image url"
           }
         ],
      "creator": {
        "id": 1,
        "name": "John"
      }
    }
    ```

* Error response: Couldn't find a project with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Project couldn't be found",
      "statusCode": 404
    }
    ```

### 9-Create a Project

Creates and returns a new spot.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/projects
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "category": "Art",
          "subcategory": "Music",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "title": "App Academy",
          "imageUrl": "image.url",
          "videoUrl": "video.url",
          "fundingGoal": 30000,
          "startDate": "2022-01-10",
          "endDate": "2022-05-04",
          "description": "This sourcebook is designed for all Nightfell fans and all newcomer",
          "riskChallenges": "People may not like arts",
          "status": "not complete",
          "budget": 2000,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "creatorId": 1,
          "category": "Art",
          "subcategory": "Music",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "title": "App Academy",
          "imageUrl": "image.url",
          "videoUrl": "video.url",
          "fundingGoal": 30000,
          "startDate": "2022-01-10",
          "endDate": "2022-05-04",
          "description": "This sourcebook is designed for all Nightfell fans and all newcomer",
          "riskChallenges": "People may not like arts",
          "status": "not complete",
          "budget": 2000,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
          "category": "category is required",
          "subcategory": "subcategory is required",
          "city": "city is required",
          "state": "state is required",
          "country": "country is required",
          "title": "title is required",
          "fundingGoal": "fundingGoal is required",
          "startDate": "startDate is required",
          "endDate": "endDate is required",
          "description": "description is required",
          "riskChallenges": "riskChallenge is required",
          "budget": "budget is required",
      }
    }
    ```

### 10-Add an Image to a project based on the project's id

Create and return a new image for a spot specified by id.

* Require Authentication: true
* Require proper authorization: Spot must belong to the current user
* Request
  * Method: POST
  * URL: /api/projects/:projectId/images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image url",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "url": "image url",
    }
    ```

* Error response: Couldn't find a Spot with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Project couldn't be found",
      "statusCode": 404
    }
    ```

### 11-Edit a Project

Updates and returns an existing spot.

* Require Authentication: true
* Require proper authorization: Spot must belong to the current user
* Request
  * Method: PUT
  * URL: /api/projects/:projectId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "category": "Art",
          "subcategory": "Music",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "title": "App Academy",
          "imageUrl": "image.url",
          "videoUrl": "video.url",
          "fundingGoal": 30000,
          "startDate": "2022-01-10",
          "endDate": "2022-05-04",
          "description": "This sourcebook is designed for all Nightfell fans and all newcomer",
          "riskChallenges": "People may not like arts",
          "status": "not complete",
          "budget": 2000,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "creatorId": 1,
          "category": "Art",
          "subcategory": "Music",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "title": "App Academy",
          "imageUrl": "image.url",
          "videoUrl": "video.url",
          "fundingGoal": 30000,
          "startDate": "2022-01-10",
          "endDate": "2022-05-04",
          "description": "This sourcebook is designed for all Nightfell fans and all newcomer",
          "riskChallenges": "People may not like arts",
          "status": "not complete",
          "budget": 2000,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
          "category": "category is required",
          "subcategory": "subcategory is required",
          "city": "city is required",
          "state": "state is required",
          "country": "country is required",
          "title": "title is required",
          "fundingGoal": "fundingGoal is required",
          "startDate": "startDate is required",
          "endDate": "endDate is required",
          "description": "description is required",
          "riskChallenges": "riskChallenge is required",
          "budget": "budget is required",
      }
    }
    ```

* Error response: Couldn't find a project with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Project couldn't be found",
      "statusCode": 404
    }
    ```

### 12-Delete a Project

Deletes an existing project.

* Require Authentication: true
* Require proper authorization: Project must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/projects/:projectId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Project with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Project couldn't be found",
      "statusCode": 404
    }
    ```
## Rewards

### Create a reward for a Project based on the Project's ID

Create and return a new reward for a project specified by ID.

- Require Authentication: true
- Require proper authorization: Project must belong to the current user
- Request

  - Method: POST
  - URL: /api/projects/:projectId/rewards
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "title": "A Project",
    "price": 1.0,
    "description": "A virtual high five!",
    "physicalGoods": false,
    "estimatedDelivery": "2050-11-19"
  }
  ```

- Successful Reponse

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "id": 1,
    "projectId": 1,
    "title": "A Project",
    "price": 1.0,
    "description": "A virtual high five!",
    "physicalGoods": false,
    "estimatedDelivery": "2050-11-19",
    "createdAt": "2021-11-19 20:39:36",
    "updatedAt": "2021-11-19 20:39:36"
  }
  ```

- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body
  ```json
  {
    "message": "Validation error",
    "statusCode": 400,
    "errors": {
      "title": "Title text is required.",
      "price": "Must set a price for this reward.",
      "description": "Reward description text is required.",
      "physicalGoods": "Must select phsyical or virtual reward",
      "estimatedDelivery": "Reward delivery date must be set some time in the future."
    }
  }
  ```

### Get all rewards by Project's ID

Returns all of the rewards that belong to a project specified by ID.

- Require authentication: false
- Request

  - Method: GET
  - URL: /api/projects/:projectId/rewards
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  "Rewards": [
      {
          "id": 1,
          "projectId": 1,
          "title": "A Project",
          "price": 1.00,
          "description": "A virtual high five!",
          "physicalGoods": false,
          "estimatedDelivery": "2050-11-19",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
      }
  ]

  ```

- Error response: Couldn't find a project with the specified ID
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Project couldn't be found",
    "statusCode": 404
  }
  ```

### Get reward details based on reward ID

Returns reward details based on reward ID.

- Require authentication: true
- Request

  - Method: GET
  - URL: /api/projects/:projectId/rewards/:rewardId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  "Rewards": [
      {
          "id": 1,
          "projectId": 1,
          "title": "A Project",
          "price": 1.00,
          "description": "A virtual high five!",
          "physicalGoods": false,
          "estimatedDelivery": "2050-11-19",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
      }
  ]

  ```

- Error response: Couldn't find a reward with the specified ID
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Reward couldn't be found",
    "statusCode": 404
  }
  ```

### Update a reward

Uodates and returns an existing reward.

- Require Authentication: true
- Require proper authorization: Project must belong to the current user
- Request

  - Method: PUT
  - URL: /api/projects/:projectId/rewards/:rewardId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "title": "A Project",
      "price": 1.0,
      "description": "A virtual high five!",
      "physicalGoods": false,
      "estimatedDelivery": "2050-11-19"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "projectId": 1,
      "title": "A Project",
      "price": 1.0,
      "description": "A virtual high five!",
      "physicalGoods": false,
      "estimatedDelivery": "2050-11-19",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "Title text is required.",
        "price": "Must set a price for this reward.",
        "description": "Reward description text is required.",
        "physicalGoods": "Must select phsyical or virtual reward",
        "estimatedDelivery": "Reward delivery date must be set."
      }
    }
    ```

- Error response: Couldn't find a reward with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Reward couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a reward

Deleted an existing reward

- Require Authentication: true
- Require proper authorization: Project must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/projects/:projectId/rewards/:rewardId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Reward with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Reward couldn't be found",
      "statusCode": 404
    }
    ```

- Error response: Cannot delete rewards if campaign has reached end date

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Cannot delete rewards if campaign has reached end date",
      "statusCode": 403
    }
    ```
## Pledges

###  PL1: Get all pledges for all users (never used?)

Returns all the pledges.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/pledges
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
      "pledges": [
        {
           "id": 1,
           "creatorId": 1,
           “backerId”: 1,
           “pledgeId”: 1,
           “received”: False,
           “Reward”:  {
           “id”: 1,
           “price” 20,
           “title”: “Book for kids”,
           “status”: “Fully funded”
           },
           “Project”: {
           “id”: 1,
           status: False, (should status be a boolean?)
           }
        }
      ]
    }
    ```

### PL2: Get all pledges owned by the Current User for all their projects (low priority)
#will want associated reward title, project title, reward price, status of project, boolean for receiving the gift for the full project page which is lower priority
#for just the modal, we only need the name of the associated project

Returns all the pledges owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/pledges/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "pledges": [
        {
           "id": 1,
           "creatorId": 1,
           “backerId”: 1,
           “pledgeId”: 1,
           “received”: False,
           “Reward”:  {
           “id”: 1,
           “price” 20,
           “title”: “Book for kids”,
           “status”: “Fully funded”
           },
           “Project”: {
           “id”: 1,
           status: False, (should status be a boolean?)
           }
        }
      ]
    }
    ```

### PL3: Get all pledges associated with a Project (lower priority)
#will want associated reward title, project title, reward price, status of project, boolean for receiving the gift for the full project page which is lower priority
#for just the modal, we only need the name of the associated project

Returns all the pledges owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/pledges/project/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "pledges": [
        {
           "id": 1,
           "creatorId": 1,
           “backerId”:1,
           “pledgeId”:1,
           “received”: False
           “Reward”: {
              “id”: 1,
              “price” 20,
              “title”: “Book for kids”,
              “status”: “Fully funded”
         },
        }
      ]
    }
### PL4: Get details of a pledge from an id (never used?)

Returns the details of a Pledge specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/pledges/:pledgeId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        {
            "id": 1,
            "creatorId": 1, 
 “backerId”:1, 
 “pledgeId”:1
    }
    ```

* Error response: Couldn't find a Pledge with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

   {
  "message": "Pledge couldn't be found",
  "statusCode": 404
 }

    ```

### PL5: Create a pledge for a Reward based on the Reward’s Id (required)

Creates and returns a new Pledge for a reward based on the specified Id..

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/pledges
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
   None?
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
           "id": 1,
           "creatorId": 1,
            “backerId”:1,
            “pledgeId”:1,
            “received”: False,
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
            “Reward”: {
               “id”: 1,
               “price” 20,
               “title”: “Book for kids”,
               “status”: “Fully funded”
               }
    }
    ```
Error response: Couldn't find a Reward with the specified id
Status Code: 404
Headers:
Content-Type: application/json
Body:
{
  "message": "Reward couldn't be found",
  "statusCode": 404
}



### PL6: Edit a pledge (required)

Updates and returns an existing Pledge.

* Require Authentication: true
* Require proper authorization: Pledge must belong to the current user
* Request
  * Method: PUT
  * URL: /api/pledges/:pledgeId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
         {
          "id": 1,
          "creatorId": 1,
          “backerId”:1,
          “pledgeId”:1,
          “received”: False, #this part could change
          “Reward”: {
            “id”: 1,   #this part could change
            “price” 20,
            “title”: “Book for kids”,
            “status”: “Fully funded”
            }
        }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
          "id": 1,
          "creatorId": 1,
          “backerId”:1,
          “pledgeId”:1,
          “received”: False,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          “Reward”: {
             “id”: 1,
             “price” 20,
             “title”: “Book for kids”,
             “status”: “Fully funded”
             }
      }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "address": "Street address is required",
        "city": "City is required",
        "state": "State is required",
        "country": "Country is required",
        "lat": "Latitude is not valid",
        "lng": "Longitude is not valid",
        "name": "Name must be less than 50 characters",
        "description": "Description is required",
        "price": "Price per day is required"
      }
    }
    ```

* Error response: Couldn't find a Pledge with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Pledge couldn't be found",
      "statusCode": 404
    }
    ```

### PL7: Delete a pledge (required)

Deletes an existing Pledge.

* Require Authentication: true
* Require proper authorization: Pledge must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/pledges/:pledgeId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Pledge with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Pledge couldn't be found",
      "statusCode": 404
    }
    ```

## Search

###  S1: Get all search results for any user

Returns all the projects matching search parameters

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/search
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Projects": [
        {
          "id": 1,
          "creatorId": 1,
          "category": "Art",
          "subcategory": "Music",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "title": "App Academy",
          "imageUrl": "image.url",
          "videoUrl": "video.url",
          "fundingGoal": 30000,
          "startDate": "2022-01-10",
          "endDate": "2022-05-04",
          "description": "This sourcebook is designed for all Nightfell fans and all newcomer",
          "riskChallenges": "People may not like arts",
          "status": "not complete",
          "budget": 2000,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

* Error response: Couldn't find a Project with the specified parameters
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "No Projects could be found",
      "statusCode": 404
    }
    ```


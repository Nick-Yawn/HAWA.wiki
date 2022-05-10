# 0: User Auth
- Login
- Signup
- Demo User

# 1: Projects

As a logged-in user...
- C - I can create a Project with a title
- R - I can view my Projects
- U - I can add or edit the Project title, repository link, and live link
- D - and Project creator, I can delete my Project if I choose to and I am absolutely sure

# 2: Features

As a logged in user that has accessed a Project...
- C - I can define features for a Project that I created
- R - I can clearly see the current Features defined for a Project
- U - I can edit the names of Features
- D - I can remove Features and their associated Routes and User Stories from a Project

# 3: Routes

As a logged in user which is working on a Feature on a Project...
- C - I can add Routes to the Feature, specifying Front-End or API, including an HTTP method if applicable
- R - I can clearly see the Routes defined for a Feature
- U - I can edit the path, type, and method of Routes on a Feature
- D - I can remove Routes from a Feature

# 4: User Stories

As a logged in user which is working on a Feature...
- C - I can add User Stories, including the appropriate CRUD operation, to the Feature
- R - I can clearly see the User Stories defined for a Feature
- U - I can edit the story and/or the operation of User Stories on a Feature
- D - I can remove a User Story from the Feature

# 5: Acceptance Criteria

As a logged in user which is working on a User Story...
- C - I can add Acceptance Criteria to the User Story
- R - I can clearly see the Acceptance Criteria defined for a User Story
- U - I can edit the Acceptance Criteria
- D - I can remove the Acceptance Criteria from the User Story

# 6: GitHub Flavored Markdown (GFM) Conversion

As a user who wishes to convert their defined Project into a GitHub Wiki-compatible format...
- C - V1: I can create a Conversion with pre-made Templates: 
  - Routes by Feature
  - User Stories by Feature 
  - Acceptance Criteria by User Story
- C - V2: I can create a Conversion with a custom Template
- R - I can see and access prior Conversions
- U - I can re-convert updated Projects into up-to-date Conversions
- D - [ deleting Conversions is not planned at this time ]

# 7: Sharing

- C - As the creator of a Project on HAWA, I can add my teammates a Project.
- R - As a user, I can see the other users with access to a Project
- D - As the creator of a Project, I can remove a user from the Project

# 8: Reviews

As a user of HAWA...
- C - I can add my review of the site, specifying whether or not this review may be made public
- R - I can read my review of the site
- U - I can edit my review of the site
- D - I can delete my review of the site

As an administrator of HAWA...
- R - I can read reviews created by users
- U - I can approve or reject submitted reviews for public view
- U - I can edit the review in order to reply to the user

# 9: Newsfeed

As a user...
- R - I can read the latest Article on the homepage of HAWA
- R - I can read all Articles

As an administrator of HAWA...
- C - I can create Articles detailing changes and updates to HAWA
- U - I can edit Articles
- D - [ deleting Articles is not planned at this time ]


# 10: Sockets

As a logged-in user that is working on any aspect of a Project, I can see the changes that other users on the Project are making in real time.
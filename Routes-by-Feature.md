# 0: User Auth

### Front-End
- `/login`
- `/signup`

### API

- `POST /api/session` login
- `POST /api/users` signup
- `GET /api/users/logout` logout

# 1: Projects

### Front-End

- `/projects` Project selection / creation page
- `/projects/:id` single Project entrypoint, includes sub-elements

### API

- `GET /api/projects`
- `GET /api/projects/:id`
- `POST /api/projects`
- `PUT /api/projects/:id`
- `DELETE /api/projects/:id`

# 2: Features

### Front-End

- `/projects/:id` Features are interacted with dynamically

### API

- `GET /api/projects/:project_id` eager loads Features on Project
- `POST /api/projects/:project_id/features` create a new Feature
- `PUT /api/features/:id` update Feature
- `DELETE /api/features/:id` delete Feature

# 3: Routes

### Front-End

- `/projects/:id` Routes are interacted with dynamically

### API

- `GET /api/projects/:project_id` eager loaded on Features
- `POST /api/features/:feature_id/routes`
- `PUT /api/routes/:id`
- `DELETE /api/routes/:id`

# 4: User Stories

### Front-End

- `/projects/:id` User Stories are interacted with dynamically

### API

- `GET /api/projects/:project_id` eager loaded on Routes
- `POST /api/features/:feature_id/user-stories`
- `PUT /api/user-stories/:id`
- `DELETE /api/user-stories/:id`

# 5: Acceptance Criteria

### Front-End

- `/projects/:id` Acceptance Criteria are interacted with dynamically

### API

- `GET /api/projects/:project_id` eager loaded on User Stories
- `POST /api/user-stories/:user_story_id/acceptance-criteria`
- `PUT /api/acceptance-criteria/:id`
- `DELETE /api/acceptance-criteria/:id`

# 6: GitHub Flavored Markdown (GFM) Conversion

### Front-End

- `/projects/:project_id/convert` 

### API

tbd

# 7: Sharing

### Front-End

- `/projects/:id/` sharing interface

### API

- `GET /api/projects/:id/users`

# 8: Reviews

### Front-End


### API


# 9: Newsfeed

### Front-End


### API



# 10: Sockets


### Front-End


### API


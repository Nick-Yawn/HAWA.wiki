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
- `/projects/:project_id` single Project entry

### API

- `GET /api/projects`
- `GET /api/projects/:project_id`
- `POST /api/projects`
- `PUT /api/projects/:project_id`
- `DELETE /api/projects/:project_id`

# 2: Features

### Front-End

- `/projects/:project_id` displays Features in sidebar
- `/projects/:project_id/features/:feature_id` highlights single Feature for editing / deletion

### API

- `GET /api/projects/:project_id` eager loads Features on Project
- `POST /api/projects/:project_id/features` create a new Feature
- `PUT /api/features/:feature_id` update Feature
- `DELETE /api/features/:feature_id` delete Feature

# 3: Routes

### Front-End

- `/projects/:project_id/features/:feature_id/routes/:route_id` highlight single Route for editing / deletion

### API

- `GET /api/projects/:project_id` eager loaded on Project Features
- `POST /api/features/:feature_id/routes`
- `PUT /api/routes/:route_id`
- `DELETE /api/routes/:route_id`

# 4: User Stories

### Front-End


### API



# 5: Acceptance Criteria

### Front-End


### API



# 6: GitHub Flavored Markdown (GFM) Conversion

### Front-End


### API



# 7: Sharing

### Front-End


### API



# 8: Reviews

### Front-End


### API


# 9: Newsfeed

### Front-End


### API



# 10: Sockets


### Front-End


### API


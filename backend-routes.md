# Backend Routes


## HTML
* GET /     StaticPagesController#root


## API Endpoints

### users
* GET /api/users - returns the user information of displayed answers and questions and for the User Search feature
* POST /api/users - sign up new user

### session
* POST /api/session - log in
* DELETE /api/session - log out

### questions
* GET /api/questions - returns questions
* GET /api/questions/:id - returns question show page (answers should be here through component? no backend GET answer route needed?)
* POST /api/questions - creates question
* PATCH /api/questions/:id - edit question
* DELETE /api/questions/:id - remove question

### answers
* POST /api/questions/:question_id/answers - creates answer
* PATCH /api/questions/question_id:id - edit answer
* DELETE /api/questions/question_:id - remove answer

### tags
* GET /api/tags - returns all tags
* GET /api/tags/:tag_id - returns questions with tag

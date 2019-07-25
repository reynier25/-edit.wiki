Components organized as follows:

* Root
    * App
        * Nav bar
        * (main component)
        * Footer


Following routes will render components between Nav bar and Footer:

* /
    * Splash
* /login
    * SessionForm
* /signup
    * SessionForm
* /questions
    * QuestionIndex
        * QuestionIndexItem
* /users
    * UserIndex
* /users/userId
    * Profile Component
    * QuestionIndex
        * QuestionIndexItem
    * AnswerItem
* /questions/new
    * QuestionForm
* /questions/questionId
    * QuestionShow
        * AnswerItem
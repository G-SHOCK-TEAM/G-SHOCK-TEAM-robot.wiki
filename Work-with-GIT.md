Branches:

   - Feature/{name of the functionality} when you add a new functionality to the system
   - Fix-Request/{name of the functionality} when you want ask for a fix or some performance issues
   - Fixed/{name of the functionality} if you refactor or fix some issues

To merge your codes:
1. Create a valid branch(branch name must be unique).
2. Push it to the repository.
3. Ask someone to review your code and create a pull request.
4. Check if he review and care about your pull request

Everyday refresh your local repository(git pull origin master)

Every new implementations comes with the documentation of the codes. Please care about the documentation. It is as important as the implementation. We use TDD to implement things.

    - Before you implement something pull the master branch.
    - Check if there is some classes to help you implementing faster 
      your functionality.
    - If you need some tools ask the cow workers if something exist.
    - Refactor the exist tool that you are going to use it if needed.
    - It all test passed you can start to implement the new functionality.
    - Never push if some tests are not passing.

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
    - Check if there is some classes to help you implementing faster your functionality.
    - If you need some tools ask the cow workers if something exist.
    - Refactor the exist tool that you are going to use it if needed.
    - It all test passed you can start to implement the new functionality.
    - Never push if some tests are not passing.

**_Prefer 'git rebase' to 'git merge'_**. Use 'git rebase master' before creating pull request to master branch. Git rebase allows you to maintain simple linear structure of the project. 

When you use 'git rebase', you will have to resolve conflicts very often. Resolve conflicts at particular stage, then check the status, use 'git add' and then 'git rebase --continue'. Remember that 'git status' is your friend! 

After resolving all conflicts you can use 'git pull' and then 'git push' commands to push the changes to the remote repository. Then, just create a pull request.
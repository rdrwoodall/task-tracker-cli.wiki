# Project Requirements

1. Create a new public repo on GitHub
2. Complete the project according to the requirements and push your code the GitHub repo
3. Add README.md file with instructions to run the project and the project page URL
4. Once done, submit your solution to help the others learn and get feedback from the community

# App Requirements

The application should run from the command line, accept user actions and inputs as arguments, and store the tasks in a JSON file. The user should be able to:

- Add, Update, and Delete tasks
- Mark a task as in progress or done
- List all tasks
- List all tasks that are done
- List all tasks that are not done
- List all tasks that are in progress

# Constraints to Guide the Implementation:

- You can use any programming language to build this project.
- Use positional arguments in command line to accept user inputs.
- Use a JSON file to store the tasks in the current directory.
- The JSON file should be created if it does not exist.
- ~~Use the native file system module of your programming language to interact with the JSON file.~~
- ~~Do not use any external libraries or frameworks to build this project.~~
- Ensure to handle errors and edge cases gracefully.

## Task Properties

Each task should have the following properties:
```
{
    id: A unique identifier for the task
    description: A short description of the task
    status: The status of the task (todo, in-progress, done)
    createdAt: The date and time when the task was created
    updatedAt: The date and time when the task was last updated
}
```
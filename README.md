# Todo List

Add tasks, check off completed work, and clear finished items in one step.

**[Open the task list](https://quadrantbs.github.io/TodoList/)**

Enter a task and select **Add Todo**. Mark the task complete, then select **Clear Completed** to remove finished tasks. Reload the page to see the remaining list. Tasks stay in this browser’s `localStorage`.

## Run locally

```sh
npm ci
npm start
```

[App.js](src/App.js) manages the list and saves changes. [TodoList.js](src/TodoList.js) renders the collection, and [Todo.js](src/Todo.js) renders an individual task. Run `npm run build` to produce the static bundle.

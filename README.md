1. Structure
App.jsx → Main component managing state (todos, input) and rendering the UI.

TodoItem.jsx → Child component for displaying each todo and its delete button.

App.css → Styles the layout, input, buttons, and todo items.

2.Key Concepts

1.State(useState)
       .Todos stores all tasks; 
       .Input stores typed text by the suer.
2.Controlled Input
       .Input values is tried to state;
       .changes update via onChange(Event Handler).
3.Props
       .Data and functions like deleteTodos are passed from parent to child.
4.Event handling
        .onClick triggers functions for adding/deleting tasks.
5.List Rendering
         .todos.map() generates <TodoItem> components dynamically.
6.Immutability
          .State is never mutated directly;
          .new arrays are created ([...todos,newTodo]).

3.How It works 
User types a task → updates input state.
User clicks Add → task is added to todos; input clears.
App re-renders → all todos are displayed using TodoItem.
User clicks Delete → that task is removed; app re-renders.

#demo
<img width="621" height="399" alt="image" src="https://github.com/user-attachments/assets/ec418f43-3869-4712-ad8b-516d551cd5af" />

 # live 
https://react-to-do-eight-teal.vercel.app/ 

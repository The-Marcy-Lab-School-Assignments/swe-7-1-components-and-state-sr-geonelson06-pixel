# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**

A React component is a reusable, self-contained piece of UI defined as a function (or class) that returns elements to render on the screen. JSX is a syntax extension for JavaScript that allows you to write UI code that looks similar to HTML, but is actually compiled into JavaScript function calls. Unlike plain HTML, JSX allows embedding JavaScript expressions inside curly braces and uses slightly different attribute names, such as className instead of class. JSX must also return a single parent element.

```jsx
const Greeting = () => {
  return <h1>Hello, world!</h1>;
};
```

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**

Browsers cannot run .jsx files directly because JSX is not valid JavaScript syntax. A build step is required to transform JSX into standard JavaScript that the browser can interpret. This process, often referred to as “compiling,” converts JSX into function calls like React.createElement. Tools like Vite handle this transformation and also bundle and optimize the code for efficient delivery to the browser.

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**

The useState hook returns an array containing two values: the current state and a function used to update that state. These are typically destructured into a variable and a setter function, such as [count, setCount]. The state value is used to render dynamic data in the component, while the setter function updates the state and triggers a re-render. Importantly, state should never be modified directly; updates must go through the setter function.

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**

Lifting state up refers to moving state from a child component to a common parent so that multiple components can share and stay synchronized with the same data. This is necessary when different components depend on or need to modify the same piece of state. By centralizing the state in the parent and passing it down via props, React maintains a predictable, one-way data flow.

For example, if two sibling components both need access to a shared input value, that value should be stored in their parent component rather than separately in each child.

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(['apples', 'bananas']);

  const addItem = () => {
    items.push('cherries');
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => <li key={i}>{item}</li>)}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

**Your answer:**

The issue in the original code is that it mutates the existing state array using items.push('cherries'). React relies on immutability to detect changes, and mutating the same array does not create a new reference, so React may not trigger a re-render.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(['apples', 'bananas']);

  const addItem = () => {
    setItems([...items, 'cherries']);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => <li key={i}>{item}</li>)}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

This works because a new array is created using the spread operator, giving React a new reference to compare. The original code fails because it modifies the existing array in place, preventing React from recognizing that the state has changed.
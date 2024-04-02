# `useBrainstack` Hook Documentation

## Overview

`useBrainstack` is a custom React hook provided by the `@brainstack/react` library, designed to facilitate state management and event-driven interactions in React applications. It serves as the primary interface for components to interact with the global state and event hub provided by BrainStack.

## Responsibilities

- **State Management**: Allows components to access and mutate a shared global state.
- **Event Handling**: Enables components to listen for global events and emit events to the global event hub.
- **Logging**: Provides access to a logging interface for debugging and tracking application behavior.

## Dependencies

- `@brainstack/react`: This hook is part of the `@brainstack/react` library and requires the library to be installed and properly configured in your project.

## State Management

### State Variables

- `store`: An object representing the global state managed by BrainStack. It provides methods to access and mutate the state.

### Methods

- `getValue(fieldPath: string)`: Retrieves a value from the global state using a dot-separated path.
- `createEventHandlerMutator(fieldPath: string)`: Returns a function to mutate deeply nested fields in the state, suitable for binding to event handlers of input elements.

## Events

### Listening and Emitting

- `useOn(event: string, handler: Function, deps: any[])`: Registers a handler to be called when a specified event is emitted. Dependencies (`deps`) are specified to control the effect's re-subscription.
- `store.emit(event: string, data?: any)`: Emits an event with optional data to the global event hub.

## Data Structures

### `BrainStackContext`

This context object contains properties and methods exposed by `useBrainstack`, including:

- `store`: The global state object.
- `log`: An object providing logging methods (`info`, `error`, `verbose`).

## Integration Points

- **BrainStackProvider**: Components using `useBrainstack` must be wrapped in a `BrainStackProvider` to access the BrainStack context must be placed within `RootLayout` at `app/layout.tsx`.
- **Event Handlers and State Mutations**: `useBrainstack` integrates closely with UI components for handling events and state mutations, facilitating a reactive user interface.

## Error Handling

- Errors in event handlers or state mutations should be caught and logged using the `log` object provided by `useBrainstack`.

## Performance Considerations

- Avoid excessive deep nesting in the global state to ensure efficient state updates and retrievals.
- Use memoization techniques where applicable to prevent unnecessary re-renders or effect executions.

## Examples

### Accessing Global State

```javascript
const { getValue } = useBrainStack();
const userName = getValue('user.name');
```

### Mutating Global State

```javascript
const { createEventHandlerMutator } = useBrainStack();
const updateUserName = createEventHandlerMutator('user.name');
// In a component:
<input type="text" onChange={updateUserName} />
```

### Listening to Events

```javascript
const { useOn, log } = useBrainStack();
useOn('INCREMENT', () => {
  log.info('INCREMENT event received!');
  // Additional logic...
}, []);
```

### Creating Global State

To create a BrainStack instance with options, utilize the `BrainStackProvider`, and then use the `useBrainStack` hook within your application, follow the steps outlined below. This example demonstrates how to set up the `@brainstack/react` library in a React application, configure it with custom options, and access the BrainStack context within a component.

#### Step 1: Installation

First, ensure that `@brainstack/react` is installed in your project. If not, you can add it using npm or yarn:

```bash
npm install @brainstack/react
# or
yarn add @brainstack/react
```

#### Step 2: Creating a BrainStack Instance

Use the `createBrainstack` function to create a new BrainStack instance with customized options. This function will return a `BrainStackProvider` component and the `useBrainStack` hook that you can use throughout your application.

```javascript
// src/BrainStackConfig.js
import React from 'react';
import { createBrainstack } from '@brainstack/react';

// Define custom options for your BrainStack instance
const options = {
  eventHubOptions: [],  // Custom event hub options (if any)
  stateOptions: { count: 1 },  // Initial state options
  loggerOptions: [5],  // Logger options for verbosity level
  authIntegration: {
    // Authentication integration settings (if needed)
  },
};

// Create the BrainStack instance
const { BrainStackProvider, useBrainStack } = createBrainstack(options);

export { BrainStackProvider, useBrainStack };
```

#### Step 3: Wrapping Your Application with `BrainStackProvider`

Wrap your application or the relevant part of your application with the `BrainStackProvider`. This step is crucial as it provides the necessary context for the `useBrainStack` hook.

```javascript
// src/App.js
import React from 'react';
import { BrainStackProvider } from './BrainStackConfig';
import BrainStackApp from './BrainStackApp';

const App = () => {
  return (
    <BrainStackProvider>
      <BrainStackApp />
    </BrainStackProvider>
  );
};

export default App;
```

#### Step 4: Using `useBrainStack` in Your Application

Now, you can use the `useBrainStack` hook within any component that is a child of `BrainStackProvider` to access and manipulate the global state, listen to events, and use the logging functionality.

```javascript
// src/BrainStackApp.js
import React from 'react';
import { useBrainStack } from './BrainStackConfig';

const BrainStackApp = () => {
  const { store, log, useOn, createEventHandlerMutator, getValue } = useBrainStack();

  // Example: Registering an event handler
  useOn('INCREMENT', () => {
    log.info('INCREMENT event received!');
    store.mutate((s) => ({ count: s.count + 1 }));
  });

  // Example: Accessing global state
  const count = getValue('count');

  // Example: Mutating global state
  const updateName = createEventHandlerMutator('user.name');

  return (
    <div>
      <h1>BrainStack App</h1>
      <p>Count: {count}</p>
      <input type="text" placeholder="Enter your name" onChange={updateName} />
      <button onClick={() => store.emit('INCREMENT')}>Increment</button>
    </div>
  );
};

export default BrainStackApp;
```

This setup demonstrates how to integrate `@brainstack/react` into your application, providing a powerful, event-driven state management system that enhances real-time collaboration features.

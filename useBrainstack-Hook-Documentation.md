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

- **BrainStackProvider**: Components using `useBrainstack` must be wrapped in a `BrainStackProvider` to access the BrainStack context.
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

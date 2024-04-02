## Overview

Enhanced to support custom processing of user and AI messages, `useCommunicationManager` now allows for the transformation of messages through provided handler functions. This feature enables applications to apply custom logic, such as sanitization, formatting, or localization, to communications prior to their storage and notification.

## Types

```typescript
type MessageProcessor = (message: string) => string;

interface UseCommunicationManagerOptions {
  userMessageCustomProcessHandler?: MessageProcessor[];
  aiMessageCustomProcessHandler?: MessageProcessor[];
}

interface Communication {
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
}

type CommunicationHistory = Communication[];
```

## Responsibilities

- **Custom Message Processing**: Applies user-defined transformations to user and AI messages before updating the application state and emitting events.
- **Communication Management**: Continues to handle internal event processing, state management, and history access, now with the added capability of custom message processing.

## Public Methods

```typescript
function getHistory(limit: number): CommunicationHistory {
  // Implementation details...
}
```

- `getHistory(limit: number)`: Fetches the most recent communications, up to the specified limit, from the application state.

## Integration and Usage

Upon initialization, `useCommunicationManager` accepts an options object that can include custom processing handlers for both user and AI messages. These handlers are applied in sequence to each message, allowing for comprehensive and flexible message transformations.

## Example Initialization

```typescript
import useCommunicationManager from './useCommunicationManager';

const userMessageHandlers: MessageProcessor[] = [
  (message) => message.trim(),
  (message) => message.toUpperCase(), // Example transformation
];

const aiMessageHandlers: MessageProcessor[] = [
  (message) => message.replace(/\s+/g, ' '), // Condense whitespace
];

const { getHistory } = useCommunicationManager({
  userMessageCustomProcessHandler: userMessageHandlers,
  aiMessageCustomProcessHandler: aiMessageHandlers,
});
```

This setup demonstrates how to provide custom processing functions for both user and AI messages, showcasing the flexibility in handling communications according to application-specific requirements.

## Events

- **Emitting**:
  - `communication.user.new`: Indicates a new user communication, processed by custom handlers, has been added.
  - `communication.ai.new`: Indicates a new AI communication, processed by custom handlers, has been added.

## Potential Improvements

- **Handler Execution Control**: Introduce options to control the execution order of handlers or to bypass certain handlers based on runtime conditions.
- **Enhanced Error Handling**: Implement error handling mechanisms specific to the execution of custom processing handlers, ensuring that message processing errors are gracefully managed.

By integrating custom message processing capabilities, the `useCommunicationManager` hook offers unparalleled flexibility in managing communications, enabling applications to implement sophisticated message transformation logic seamlessly within the BrainStack framework.
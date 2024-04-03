## Overview
`useIBrain` is a sophisticated, generic React hook designed for seamless integration with AI capabilities, leveraging OpenAI's language models. It orchestrates dynamic interactions with AI, processing user inputs, navigating complex decision-making processes, and executing actions within a structured framework of tools and tasks. Its standout feature is the ability to dynamically adapt to different microapps within the ecosystem, enabling customized AI interactions based on specific domain requirements.

## Responsibilities
- **Dynamic AI Communication**: Facilitates real-time interactions with AI models to process user inputs, ensuring contextually relevant and coherent responses.
- **Adaptive Task Management**: Dynamically manages tasks by breaking down complex requests into actionable steps using a mix of predefined and AI-recommended tools.
- **Event-Driven Modular Workflow**: Leverages BrainStack to emit and listen for events, enabling a modular system that updates in real-time based on AI insights and task outcomes.
- **Customizable Tool Invocation**: Allows dynamic invocation of tools based on AI recommendations, tailored to the specific needs of each microapp within the ecosystem.

## Dependencies
- **OpenAI SDK**: Essential for interactions with OpenAI's language models.
- **BrainStack**: Employed for state management, event handling, and facilitating seamless communication across the application.

## Lifecycle

![](https://cdn-0.plantuml.com/plantuml/dpng/dPFDRjjA38NtUWfUhnB0rzqRSH0tJLe3CHeaARefKB0ZMXv4ugZpayHz-WurKYQoYYwwCIJoupaKILyuZzQ7fYx-ytjg2FQe7iaMROngfLja3rkjh5ctxIWu2uusxorgdW4wI8yJeelU-wZPKVbrGdOcH_XHR5ppW2vHyZ1DmHOPAxAloBQoOsgzWHlaAaGAjgQakaFNcvljaPenAIKFHR5QmOQrrrZhN-YrOLYjYc54yFzvFufbfkWRdwnlD_18XtdK1ysUAjlLddPw7mwCZLPmJ-oCFSJADdYueqexRryzaguuv94iUueikBvOIx6BbbYMlM2dbwokdeWzV48kQysLo6Qnjyq_M5rLP84w_eGMrM8ECsMQ9h1MNK-BuCWkc9vdIVhIiASN7x26MsiKETSvvCQp-gN5dOVMcgRrxtu6ieVOhsPLXv8Sg2GqXxrstjWuD1ydx-RGo9G1dz4IavC0ZWAd1Igldz1JEefiBAzYIqDEzd17qThvCIPtieHrMQxTWPK4vEDIpTKBgJ2iesUp-XL7kK1mIrpAbyUPUffYQscHKbQafPFnl8GJNavnEUH6qoeabINlo0VBOCcrXXsbcoAbdRIwnKVHHIwx0uQFGPV8Yh9JaibE7NQ9TJfsUHjzUHwof0hv6StkSojWB3-0IWDdUWOVqmvsni8kMByd2wY4SuF0qRzT1jfedtRUi-aQSyKKnWcSj_SL8t5sDhHtVlx7BGgbkVh-nP7jbtJKcB3IGU-v8of_I5ZynWR5lnJbXgy7wEzDvytbgojflAJq_spQcjwUxsXjrphgJyibNrmGbw6fVmC0)

### Lifecycle Steps
1. **Initialization**: The `useIBrain` hook is initialized with an API key and AI integration setting. This setup configures the hook to communicate with the AI language model and prepares it for dynamic interaction within the application.

2. **Dynamic Sensory Input Registration**: Through the `addSensoryInput` method, `useIBrain` allows for the dynamic registration of sensory inputs. These inputs are associated with specific events and actions, enabling customized AI interactions for each microapp.

3. **Event Handling**: When a registered event occurs, `useIBrain` triggers the corresponding action (e.g., "hear", "think", "talk") based on the event's associated action type. This step is crucial for processing user inputs and navigating the decision-making process.

4. **Contextual Processing**: For each triggered action, `useIBrain` crafts a prompt or query that incorporates the event's context, interaction history, current state of awareness, and any relevant tools from the toolset. This crafted prompt is then processed by the AI language model (LLM).

5. **AI Processing**: The AI language model processes the prompt/query and returns a response. This response is used to determine the next steps in the interaction process.

6. **Decision Making and Tool Guidance**: Based on the AI's response and the available tools, `useIBrain` determines the next action. This could involve utilizing a specific tool from the toolset, updating the state of awareness, or executing a default behavior if no specific tool applies.

7. **Task Execution**: If further actions are required, `useIBrain` may create new tasks for execution. These tasks are managed by the Task Manager and executed as per the tool's logic.

8. **Task Wait (Optional)**: If a task requires user feedback or input, it enters a waiting state. During this state, feedback events may be emitted to tools, allowing them to interact with the user or wait for further instructions.

9. **Task Feedback (Optional)**: After receiving user feedback or completing any necessary waiting period, the task resumes processing. Feedback events may be emitted to update the task status or provide additional information to tools.

10. **Completion**: The process concludes with the completion of tasks and the execution of the determined actions. There is no direct communication back to `useIBrain`; actions are carried out through tasks and events.

```plantuml
@startuml
!theme hacker
participant MicroApp
participant "useIBrain" as IBrain
participant "useBrainStack" as BrainStack
participant "useMicroBrainStack" as MicroBrainStack
participant "Task" as Task
participant "Task Manager" as TaskMgr
participant "AI Language Model" as AILM
participant "Tool" as Tool

== Initialization ==
MicroApp -> IBrain: Initialize\n(API key, AI integration)

== Dynamic Sensory Input Registration ==
IBrain -> BrainStack: Register sensory inputs\n(addSensoryInput)

== Event Handling ==
BrainStack -> IBrain: Trigger event (e.g., "communication.user.new")

== Contextual Processing ==
IBrain -> IBrain: Craft prompt/query\n(includes context, history, tools, micro awareness, macro awareness)
activate Task
IBrain -> Task: Create Task AI Request
IBrain -> TaskMgr: AddAsyncTask

== Task Execution ==
TaskMgr -> Task: Enqueue Pending State
TaskMgr -> Task: Active State

== AI Processing ==
Task -> AILM: Process prompt/query
AILM -> Task: Return response

== Decision Making and Tool Guidance ==
Task -> Task: Process Tool Call

== Tool Execution ==
activate Tool
Tool -> TaskMgr: Optionally create new tasks for further actions
Tool -> MicroBrainStack: Emit micro action events
Tool -> BrainStack: Emit macro action events

== Task Wait <<Optional>> ==
TaskMgr -> Task: Waiting_User State
MicroBrainStack -> Tool: Emit feedback event <<Optional>>
BrainStack -> Tool: Emit feedback event <<Optional>>

== Task Feedback <<Optional>> ==
TaskMgr -> Task: Processing State
deactivate Tool

== Completion ==
Task -> TaskMgr: Final State
deactivate Task
@enduml
```

## State Management
`useIBrain` does not directly manipulate state but interacts with the global state managed by BrainStack. This interaction includes reading context for AI processing and responding to state changes triggered by tool executions.

## Methods
`useIBrain` provides a method `addSensoryInput` for dynamically registering sensory inputs associated with specific events and actions within a microapp context.

```typescript
addSensoryInput(input: TIBrainAddSensoryInput<ActionType, EventType>): void;
```

## Events
`useIBrain` emits and listens for a variety of events within the BrainStack ecosystem to facilitate communication between the AI model, the application, and the user.


### TypeScript Types Definition

First, let's define the types that will be used by the `createUseIBrain` factory function:

```typescript
// Defines the structure of a tool, including its execution function
interface ToolDefinition<TArgs, TResult> {
  name: string;
  description: string;
  execute: (args: TArgs) => Promise<TResult>;
}

// Defines the structure for registering sensory inputs
interface TIBrainAddSensoryInput<E, A, TArgs, TResult> {
  eventType: E;
  actionType: A;
  tools: ToolDefinition<TArgs, TResult>[];
}

// Defines the input parameters for initializing useIBrain
interface TIBrainInput {
  apiKey: string;
  aiIntegration: 'openai' | 'togetherai';
}

// Defines the output of the createUseIBrain factory function
interface TIBrainOutput<E, A, TArgs, TResult> {
  addSensoryInput: (input: TIBrainAddSensoryInput<E, A, TArgs, TResult>) => void;
}
```

### Factory Function Definition

With the types defined, we can now create the `createUseIBrain` factory function. This function will initialize the useIBrain hook with the necessary API key and AI integration settings. It will return an object containing the `addSensoryInput` method, which allows for dynamic registration of sensory inputs based on the specified event and action types, along with the relevant tools.

```typescript
function createUseIBrain<E, A, TArgs, TResult>(
  config: TIBrainInput
): TIBrainOutput<E, A, TArgs, TResult> {
  // Initialization logic here...
  // For example, setting up the connection with the OpenAI API using the provided apiKey and aiIntegration

  const addSensoryInput = (input: TIBrainAddSensoryInput<E, A, TArgs, TResult>): void => {
    // Registration logic for sensory inputs...
    // This could involve setting up event listeners for the specified eventType
    // and defining the behavior based on the actionType and tools provided
  };

  // Return the interface with the addSensoryInput method
  return { addSensoryInput };
}
```

### Usage Example

Here's an example of how the `createUseIBrain` factory function might be used within a microapp to register sensory inputs and define custom AI interactions:

```typescript
// Define a tool for processing user messages
const processUserMessageTool: ToolDefinition<{ message: string }, void> = {
  name: "processUserMessage",
  description: "Processes a user message",
  execute: async ({ message }) => {
    console.log(`Processing message: ${message}`);
    // Additional logic to process the message...
  },
};

// Initialize useIBrain with API key and AI integration
const { addSensoryInput } = createUseIBrain<"communication.user.new", "hear", { message: string }, void>({
  apiKey: "your-openai-api-key",
  aiIntegration: "openai",
});

// Register a sensory input for handling new user communications
addSensoryInput({
  eventType: "communication.user.new",
  actionType: "hear",
  tools: [processUserMessageTool],
});
```


## Data Structures
- **TIBrainInput**: Configuration for initializing `useIBrain`.
- **TIBrainOutput**: The output interface of the `createUseIBrain` factory function.
- **TIBrainAddSensoryInput**: Defines the sensory input configuration.

## Integration Points
- **BrainStack**: For managing state and events, crucial for orchestrating complex workflows and AI interactions.
- **Microapps**: Each microapp can utilize `useIBrain` to define its interaction model with the AI based on its domain-specific needs.

## Task AI Request

```typescript
function createTaskAiRequest<TArgs, TResult>(
  description: string,
  prompt: string,
  tools: ToolDefinition<TArgs, TResult>[],
  options: TaskOptions
): Task {
  return {
    id: generateUniqueId(),
    description,
    executeFn: async (abortSignal: AbortSignal) => {
      try {
        const response = await openAI.createCompletion({
          prompt,
          max_tokens: 50,
          stop: ["\n"],
          signal: abortSignal,
        });
        // Process the response with the tools
        for (const tool of tools) {
          // Assume the response contains data that matches the tool's expected arguments
          const toolArgs = extractToolArgsFromResponse<TArgs>(response, tool.parameters);
          await tool.execute(toolArgs);
        }
      } catch (error) {
        if (options.onAbort) options.onAbort();
        console.error("Task aborted or failed", error);
      }
    },
    status: 'Pending',
    createdAt: new Date(),
    options,
  };
}
```

## Error Handling
Implements robust error handling for AI interactions, tool invocations, and task management, utilizing BrainStack's event system for broadcasting errors and managing fallbacks.

## Performance Considerations
Optimizes performance by efficiently managing events, minimizing unnecessary state updates, and leveraging BrainStack's optimized state management capabilities.

## Examples
Due to the complexity and integration depth of `useIBrain`, example usage will primarily focus on initializing the hook with necessary parameters (API key, AI integration choice), and demonstrating basic interaction patterns (hearing, thinking, talking) within a React component.

```typescript
// Example initialization and usage of useIBrain for a microapp
const microAppIBrain = createUseIBrain<ActionType, EventType>({
  apiKey: "your-api-key",
  aiIntegration: "openai",
});

microAppIBrain.addSensoryInput({
  eventType: "communication.user.new",
  actionType: "hear",
  tools: [/* Array of tools relevant to this microapp */],
});
```
## Implementation Example

To illustrate a microapp implementation of `useIBrain` with complete TypeScript typings and an example use case, let's consider a microapp designed for customer support. This microapp aims to automatically respond to user queries by leveraging AI capabilities.

### Step 1: Define Tool Types and Implementations

First, we define the types for the tools that our microapp will use to process and respond to user queries.

```typescript
interface QueryArgs {
  query: string;
}

interface QueryResult {
  answer: string;
}

// Tool for fetching an answer to a user query
const fetchAnswerTool: ToolDefinition<QueryArgs, QueryResult> = {
  name: "fetchAnswer",
  description: "Fetches an answer for a given user query",
  execute: async ({ query }) => {
    // Simulate fetching an answer from an AI service
    const answer = `This is a simulated answer for: ${query}`;
    return { answer };
  },
};
```

### Step 2: Initialize `useIBrain` for the Microapp

Next, we initialize `useIBrain` for our customer support microapp, specifying the API key and AI integration, and then register the sensory input for handling user queries.

```typescript
// Assuming createUseIBrain is imported from our library
import { createUseIBrain } from './useIBrain';

// Define the event and action types for our microapp
type EventType = 'communication.user.query';
type ActionType = 'respond';

// Initialize useIBrain with the necessary configuration
const { addSensoryInput } = createUseIBrain<EventType, ActionType, QueryArgs, QueryResult>({
  apiKey: "your-openai-api-key",
  aiIntegration: "openai",
});

// Register the sensory input for responding to user queries
addSensoryInput({
  eventType: "communication.user.query",
  actionType: "respond",
  tools: [fetchAnswerTool],
});
```

### Step 3: Implementing the Microapp Logic

Now, let's implement the logic for our microapp. This involves setting up the event listener for user queries and using the registered tools to process and respond to these queries.

```typescript
// Example function to simulate receiving a user query
function onUserQueryReceived(query: string) {
  // Simulate emitting an event that our useIBrain hook listens for
  // In a real application, this would involve interacting with the BrainStack event system
  const eventType: EventType = "communication.user.query";
  const actionType: ActionType = "respond";
  const queryArgs: QueryArgs = { query };

  // Directly calling the tool for simplicity in this example
  // In a real scenario, this would be handled by the useIBrain logic based on the event and action type
  fetchAnswerTool.execute(queryArgs).then((result) => {
    console.log(result.answer);
    // Further logic to display the answer to the user
  });
}

// Simulate receiving a user query
onUserQueryReceived("What are your opening hours?");
```

### Complete TypeScript Typings

For completeness, here are the TypeScript typings used in the `useIBrain` implementation:

```typescript
interface ToolDefinition<TArgs, TResult> {
  name: string;
  description: string;
  execute: (args: TArgs) => Promise<TResult>;
}

interface TIBrainAddSensoryInput<E, A, TArgs, TResult> {
  eventType: E;
  actionType: A;
  tools: ToolDefinition<TArgs, TResult>[];
}

interface TIBrainInput {
  apiKey: string;
  aiIntegration: 'openai' | 'togetherai';
}

interface TIBrainOutput<E, A, TArgs, TResult> {
  addSensoryInput: (input: TIBrainAddSensoryInput<E, A, TArgs, TResult>) => void;
}
```

This example demonstrates how a microapp can leverage the `useIBrain` hook to dynamically interact with AI models and process user inputs with a high degree of customization and flexibility. The `addSensoryInput` method allows the microapp to specify how it should respond to different types of events, making it adaptable to various use cases within the broader application ecosystem.

## Conclusion
This specification outlines the dynamic and modular approach of `useIBrain` in integrating AI capabilities into microapps, enhancing the system's adaptability and intelligence across different domains.



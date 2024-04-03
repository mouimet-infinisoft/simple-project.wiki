## Overview

This document outlines the specification for creating and using "tools" - modular, reusable functions that can be dynamically invoked by language models (e.g., OpenAI's GPT) to perform specific tasks, such as fetching data from APIs, processing information, or executing commands. These tools are designed to be generic, with strongly typed arguments and return types, facilitating seamless integration with various parts of an application.

## Responsibilities

- **Dynamic Function Invocation**: Tools are designed for dynamic invocation, allowing language models to intelligently call functions based on user input or other triggers.
- **Structured Data Processing**: Each tool processes input parameters and returns structured data, enabling straightforward integration with language model responses and application logic.
- **Event Emission**: Tools can emit events upon completion, broadcasting their results for further processing or user feedback within the application.

## Dependencies

- **OpenAI SDK**: Required for integrating with OpenAI's language models and utilizing their capabilities for function calling.
- **BrainStack (or equivalent state management and event system)**: For managing application state, handling events, and facilitating communication between tools and other application components.

## State Management

Tools themselves do not maintain internal state but may interact with the application's global state (via BrainStack or a similar system) to read data or trigger state changes based on their execution results.

## Methods

### `createTool`

A factory function for defining new tools. It encapsulates the tool's logic and metadata, ensuring each tool adheres to a consistent structure and typing.

- **Parameters**:
  - `name` (string): The unique name of the tool.
  - `description` (string): A brief description of the tool's purpose.
  - `parameters` (`ToolParameters`): Definitions of the parameters the tool accepts.
  - `requiredParameters` (array of `keyof ToolParameters`): A list of required parameter keys.
  - `execute` (`ToolFunction<TArgs, TResult>`): The function to be executed when the tool is invoked, where `TArgs` is the type of the arguments object and `TResult` is the type of the result.
- **Returns**: `ToolDefinition<TArgs, TResult>` - A complete tool definition ready for registration and use within the application.

## Events

Tools may emit events through the BrainStack event system (or an equivalent event handling mechanism) to signal their completion or to broadcast results. Event names and structures should be consistent and documented for each tool.

## Data Structures

### `ToolParameters`

Defines the expected parameters for a tool, including their types, descriptions, and possible enum values.

### `ToolFunctionArgs<T>`

A generic interface for the arguments passed to a tool's execution function, where `T` represents the argument types.

### `ToolFunction<TArgs, TResult>`

A generic type for the execution function of a tool, accepting arguments of type `TArgs` and returning a `Promise<TResult>`.

### `ToolDefinition<TArgs, TResult>`

```typescript
interface ToolParameters {
  [key: string]: {
    type: string;
    description: string;
    enum?: string[];
  };
}

interface ToolFunctionArgs<T> {
  [key: string]: T;
}

type ToolFunction<TArgs, TResult> = (args: TArgs) => Promise<TResult>;

interface ToolDefinition<TArgs, TResult> {
  name: string;
  description: string;
  parameters: ToolParameters;
  requiredParameters: (keyof ToolParameters)[];
  execute: ToolFunction<TArgs, TResult>;
}

```

Represents a complete tool definition, including its name, description, parameters, required parameters, and the execution function.

## Examples

Creating a weather fetching tool:

```typescript
// Define parameters for the getWeather tool
const getWeatherParameters: ToolParameters = {
  location: { type: 'string', description: 'Location to fetch the weather for' },
  unit: { type: 'string', description: 'Temperature unit', enum: ['Celsius', 'Fahrenheit'] },
};

// Define the execution function for the getWeather tool
const getWeather: ToolFunction<{ location: string; unit: string }, string> = async ({ location, unit }) => {
  // Implementation to fetch weather
  return `The weather in ${location} is 75 degrees ${unit}.`;
};

// Create the getWeather tool using the createTool factory function
const getWeatherTool = createTool(
  'getWeather',
  'Fetches weather information for a given location.',
  getWeatherParameters,
  ['location', 'unit'],
  getWeather
);
```

This specification provides a robust framework for integrating dynamic, function-calling capabilities into applications, leveraging the power of language models and structured data processing.
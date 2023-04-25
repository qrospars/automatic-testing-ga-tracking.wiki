# Function Documentation

This section provides documentation for each function used in the Automated Web Testing project. These functions work together to run a series of automated tests on different websites based on the configuration provided in the `config.json` file.

## Function 1: `runTests(config)`

**Description:** This function starts the testing process based on the configuration provided in the `config.json` file.

**Parameters:**
- `config`: An object containing the configuration settings.

**Returns:** None.

## Function 2: `performAction(page, action)`

**Description:** This function performs the specified action on the given page.

**Parameters:**
- `page`: The Puppeteer page instance.
- `action`: An object containing the action properties (e.g., `type`, `selector`, `next`, `waitFor`).

**Returns:** None.

## Function 3: `checkEvent(event, eventData)`

**Description:** This function checks if the given event matches the expected event data.

**Parameters:**
- `event`: An object containing the event properties (e.g., `name`, `type`, `eventParameters`).
- `eventData`: An object containing the actual event data captured during the test.

**Returns:** A boolean indicating if the event matches the expected event data.

## Function 4: `processResults(results)`

**Description:** This function processes the test results and outputs them to the console.

**Parameters:**
- `results`: An array of test results.

**Returns:** None.

## Function 5: `runTestForURL(url, actions, eventsToCheck)`

**Description:** This function runs the tests for the given URL using the specified actions and events to check.

**Parameters:**
- `url`: A string containing the URL to test.
- `actions`: An array of actions to be performed during the test.
- `eventsToCheck`: An array of events to be checked during the test.

**Returns:** An object containing the test results.

These functions provide the core functionality for the Automated Web Testing project. By understanding how each function works, you can better comprehend the overall testing process and make modifications as needed.
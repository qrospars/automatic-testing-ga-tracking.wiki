# Project Title: Automated Web Testing

This wiki page provides detailed information on how the Automated Web Testing project works and how to use it. The project is designed to run a series of automated tests on different websites based on the configuration provided in the `config.json` file.

## Table of Contents

- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Running the Tests](#running-the-tests)
- [Understanding the Results](#understanding-the-results)

## Getting Started

To get started with the project, follow these steps:

1. Clone the repository to your local machine.
2. Ensure you have the required dependencies installed (refer to the `README.md` file for details).
3. Create and configure the `config.json` file (see [Configuration](#configuration) section below).

## Configuration

The `config.json` file contains the following sections:

1. `actions`: An array of actions to be performed during the tests. Each action has the following properties:
    - `type`: The type of action (e.g., "click", "evaluate").
    - `selector`: The CSS selector for the element on which the action is performed.
    - `next` (optional): **IGNORE THIS**. Always put it to false or do not write it. It was used for a specific use case. 
    - `waitFor` (optional): The time (in milliseconds) to wait before moving on to the next action.
2. `eventsToCheck`: An array of events that are checked during the tests. Each event has the following properties:
    - `name`: A descriptive name for the event.
    - `type`: The type of event (e.g., "UA" for Universal Analytics, "GA4" for Google Analytics 4).
    - `eventParameters`: An object containing the event parameters to be checked.
3. `urls`: An array of URLs on which the tests will be performed.
4. `headless`: A string determining the headless mode for the tests (e.g., "new" for a new headless instance).
5. `concurrencyLimit`: An integer determining the maximum number of concurrent tests to be run.

Refer to the `config.template.json` file for an example configuration. Replace the placeholders with actual values as per your requirements.

## Running the Tests

After setting up the project and configuring the `config.json` file, you can run the tests using the following command:

```
node index.js
```

This command will start the testing process based on the configuration provided in the `config.json` file.

## Understanding the Results

Upon completion of the tests, the results will be output to the console. The results will display the status of each test (success or failure) and any additional information related to the test (e.g., errors encountered).

To understand the results, review the output for each URL and the corresponding actions and events. Successful tests will indicate that the configured actions and events were executed correctly. Failed tests may require further investigation to determine the cause of the failure (e.g., incorrect selector, missing event parameter).

By using this Automated Web Testing project, you can easily perform a series of automated tests on different websites to ensure the correct functioning of your web applications and tracking events.
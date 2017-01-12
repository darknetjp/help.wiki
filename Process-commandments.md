Processes are run with these guarantees to ensure safety

1. A process shall run in an environment that does not have access to the database
2. A process shall be able to do everything it needs to do with only the input files and the location of the output directory
3. All other integration and responsibilies will be handled by the wrapper process run in the environment of the worker
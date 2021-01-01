`argXtract` performs 6 main functions:
1. Disassembles a stripped binary (technically, `argXtract` doesn't do this; it uses Capstone to obtain the disassembly).
2. Identifies the application code base.
3. Identifies inline data.
4. Estimates function boundaries.
5. Determines locations within the disassembly of API calls of interest and generates call chains.
6. Traces through code and processes arguments.


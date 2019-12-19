# Call Stack
- a call stack is a mechanism for an interpreter to keep track of its place in a script that calls multiple functions 
- When a script calls a function, the interpreter adds it to the call stack and then starts carrying out the function
- Any functions that are called by that function are added to the call stack further up, and run where their calls are reached.
- When the current function is finished, the interpreter takes it off the stack and resumes execution where it left off in the last code listing.
- If the stack takes up more space than it had assigned to it, it results in a "stack overflow" error.

# Debugging 
- Using console.log() and passing in the variables that you want to check for
- Handling errors: setting a fallback in case they go to a different page thats not found

# Tools to avoid runtime errors
- quokka to evaluate your code as you type, eslint tograb errors 
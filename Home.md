# Getting started
Ctx is a lightweight tool for managing tasks by grouping them into contexts.
A context represents a working mode, project, or focus area.
You can easily switch between contexts, list them, and generate summaries of your work.

## Basic commands
### Switch to a Context
```bash
ctx sw "new context"
```

* Switches to the specified context.
* If the context does not exist, it will be created automatically.
* Running the same command again will switch back into that context.

### Free Current Context
```bash
ctx free
```

* Ends work in the current context.
* No active context remains after running this command.

### List Contexts
```bash
ctx ls
```

* Displays a list of all available contexts.

**With Intervals**
```bash
ctx ls -v
```

* Displays contexts with their recorded intervals (time periods when they were active).

### Daily Summary
```bash
ctx summary day 2025-09-04 -r minute
```

* Generates a daily summary of context usage.
* `-r minute` specifies the resolution of reporting (here: by minute).

### Delete context
```bash
ctx delete "context"
```

*Removes the context.


### Example workflow
```bash
# Morning: start with feature development
ctx sw "Development"

# Afternoon: switch to code review
ctx sw "Code Review"

# Wrap up the day
ctx free

# List contexts
ctx ls

# List contexts with intervals
ctx ls -v

# Get daily summary
ctx summary day 2025-09-04 -r minute

# Remove an interval
ctx delete "Code Review"
```


## Integration
Most commands that present data support additional switches for integration into your own workflows:

### JSON Output
```bash
ctx ls -j
```

* Returns the output in JSON format.
* Can be piped into tools like jq for processing in custom workflows.

**Example**
```bash
ctx summary day 2025-09-04 -r minute -j | jq '.'
```

### Shell-Friendly Output
```bash
ctx ls -s
```

* Returns output in a shell-friendly format.
* Useful for scripting and automation.



> This application is **terminal-first**, designed primarily to work seamlessly in the command line.  
>  
> If, during the integration of the **ctx** application in the terminal, you notice that:  
> - the output does not look as expected, or  
> - any element is not presented in a user-friendly format (e.g. JSON, shell, or another output style),  
>  
> please report the problem in the **[Issues](../../ctx/issues)** section of the repository.  
>  
> This will help us improve the presentation and ensure consistent behavior of the application.
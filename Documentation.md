# Configuration file

```yaml
version: 0.0.5               # for future migration
storePath: /home/test/.ctx.d  # storage localization, default: $HOME/.ctx.d
```

# Commands

## Global parameters

`--config`
Config file localization, default: $HOME/.ctx


## Context operations

### Create new context
`ctx create "context name"` `ctx c "context name"` `ctx new "context name"`
> **Note**  
> This command only **creates the context** but does not start it automatically.  
> To start the context, use the `switch` command.

### Switch to context
`ctx switch "context name"` `ctx sw "context name"` `ctx s "context name"`

This command starts a new interval for the given context.

- If the context is **already active**, nothing changes.  
- If **another context is active**, its interval is stopped and a new one is started for the given context.  
- If the context **does not exist**, it will be created automatically.  
- If needed, the user can specify the context **by ID** instead of name using the `--id` (`-i`) option.

> **Note**  
> Use this command to activate or switch between contexts.

### Delete context
`ctx delete "context name"` `ctx del "context name"` `ctx d "context name"` `ctx rm "context name"`

This command removes a context.

- You **cannot** use `delete` on an **active** context.  
- To stop an active context, use the `free` command first.

> **Note**  
> Always free the context before deleting it.

### Free
`ctx free` `ctx f`

This command stops the currently active context and does **not** start a new one.

### Rename
`ctx rename "old name" "new name"` `ctx r "old name" "new name"`

This command combines rename given context.

### Merge
`ctx merge "source context" "destination context"` `ctx m "source context" "destination context"` `ctx combine "source context" "destination context"`

This command combines two contexts into a single one.

### List
`ctx list` `ctx ls` `ctx l`

This command lists all contexts.

- By default, it shows only the context names.  
- Use the `--verbose` (`-v`) flag to display intervals and context item IDs.  
- Use the `--json` (`-j`) flag to get the output in **JSON** format.  
- Use the `--shell` (`-s`) flag to get the output in a **shell-friendly** format. 

### Search
`ctx search "regexp"` `ctx S "regexp"`

This command searches for contexts using **regular expressions**.

## Interval operations

## Reporting
  summarize


  edit        
  interval
  label


## Server
  serve


  version




## Administrative Commands
These commands manage the storage and configuration files used by ctx.


### init

`ctx admin init `
`ctx adm i`

Initialize the environment: create the storage directory and the initial state file, or fall back to default bootstrap behavior.

> [!WARNING]  
> Destructive operations: ctx admin init overwrites the existing state file. Back up anything important before running it.



### reset

`ctx admin reset `
`ctx adm r`

Delete all app files: removes the storage directory (recursively) and the per-user config file.

> [!WARNING]  
> Destructive operations: ctx admin reset deletes application files. Back up anything important before running it.


### archive

`ctx admin archive`
`ctx adm archive`

Archives all **inactive** contexts.

- Inactive contexts are written to the `archive` directory.
- Each context is saved as a separate file named `<ID>.ctx`.
- Re-archiving a context with the **same ID** merges its data into the existing `*.ctx` file (no duplicates created).

> **Note**  
> Active contexts are skipped. To archive an active one, stop it first (e.g., with `free`), then run `archive` again.



  completion  Generate the autocompletion script for the specified shell
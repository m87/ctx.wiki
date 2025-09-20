# Configuration file

```yaml
version: 0.0.5               # for future migration
storePath: /home/test.ctx.d  # storage localization
```

# Commands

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
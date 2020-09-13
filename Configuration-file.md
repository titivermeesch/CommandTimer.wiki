# **This information is not valid for versions equal or superior to v5**

# Structure

Each task has a structure to create your own unique command tasks.
Every task needs to be under the `tasks` element. This is how it should look : 

```
tasks:
  my_command:
    command configuration here
  test_command_2
    command configuration here
  another_command:
    command configuration here
```

## Commands

Commands is an array element with multiple commands in it. Each command will be executed according to the other configuration elements.

```
commands:
  - say This is my first command
  - mv create new_world
  - say This is another command
```

## Time

Time is an array element with multiple times in each. The command will be executed on each time in this array. The time is written in a 24h format and not AM/PM. You can also use square brackets to create a time range, you can combine that with seconds.

```
time: 
  - "09:00:00"
  - "15:30:00"
  - "11:32:14"
  - [10:00:00-14:00:00]
seconds: 40
```

## Days

Days is an array element with multiple days in it. The command will then only be executed on those days. This also works in combination with the time element above.

```
days:
  - MONDAY
  - SATURDAY
  - SUNDAY
time: 
  - 13:40:00
```

## Seconds

One of the most basic configuration elements. This is the number of seconds between each command execution.

```
seconds: 15
```

## Gender

Specify the nature of the command. This may not be clear for everyone but the next list should be clear : 

- console: Execute a command as console
- player: Each player on the server will execute the specified commands
- operator: Each player on the server will execute the specified commands as they are operator, be aware that this feature is not recommended if your server is unstable.

```
gender: console
```

## Permission

Require a permission for the command to be executed. This don't work with `gender: OPERATOR` for obvious reasons.
This works for `gender: CONSOLE` if you add `perUser: true` on that task.

```
permission: multiverse.use.command
```

## Onload

This will execute the commands on server load only, only once. It will not do anything after being executed once.

```
onload: true
```

## Random

Specify a random value for the execution of the command. 0 means that the commands will never get executed, 1 means that the commands will always be executed. Following that logic, 0.5 means that there is a 50% chance that the commands are executed.

```
random: 0.5
```

## Per user

This element is only applicable for `gender: CONSOLE`. This element will execute the command for each user according to other configuration elements like worlds or permission.

```
perUser: true
```

## Worlds

Worlds in an array of world names. Limit the command execution to only execute in certain worlds. This works for `gender: PLAYER` and `gender: OPERATOR` as well as `gender: CONSOLE` if you use `perUser: true` as explained above.

```
commands:
  - say This will only be executed in the nether
seconds: 5
worlds:
  - world_nether
```

## Execution limit

Sometimes you may want to execute your commands but only a few times, the number of executions can be limited with executionLimit.

```
executionLimit: 5
```

## Use minecraft time

Do you want to use the minecraft time instead of real life time? You can add useMinecraft time
```
time:
  - "15:20"
useMinecraftTime: true
worlds:
  - world
```

## Execution conditions

You can add different execution conditions on your commands, here are what you can use on your tasks:

* minPlayers
* maxPlayers
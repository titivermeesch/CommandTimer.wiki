| **gender**| Select the gender of the command. Default is console (Console/Operator/Player)  | **String**  | gender: 'operator'  |
| **permission**| This permission will be needed for the player if you select player in gender  | **String**  | permission: 'example.commandtimer'  |
| **onload**| Only let the command execute on server load (one time)  | **Boolean**  | onload: true  |
| **random**| Choose a value to define the % chance that the command will be executed | **Double**  | random: 0.5  |

# Structure

Each task has a structure to create your own unique command tasks.
Every task needs to be under the `tasks` element. This is how it should look : 

```
tasks:
  my command:
    command configuration here
  test command 2
    command configuration here
  another command:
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

Time is an array element with multiple times in each. The command will be executed on each time in this array. The time is written in a 24h format and not AM/PM.

```
time: 
  - 09:00:00
  - 15:30:00
  - 11:32:14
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

- CONSOLE: Execute a command as console
- PLAYER: Each player on the server will execute the specified commands
- OPERATOR: Each player on the server will execute the specified commands as they are operator, be aware that this feature is not recommended if your server is unstable.


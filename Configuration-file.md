| Element | Information | Value | Example |
| ------------- | ------------- | ------------- | ------------- |
| **commands**| Put all your commands here that you want to get scheduled  | **List**  | commands: - 'say Command1' |
| **time**| Select a time when you want  the command to get executed (specific time in day)  | **List**  | time: - '13:15:00'  |
| **days**| Specify all the days the command needs to be executed  | **List**  | days: -'MONDAY'  |
| **seconds**| Select the time between the execution of the commands | **Number**  | seconds: 30  |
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


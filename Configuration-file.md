| Element | Information | Value | Example |
| ------------- | ------------- | ------------- | ------------- |
| **commands**| Put all your commands here that you want to get scheduled  | **String List**  | commands: - 'say Command1' |
| **time**| Select a time for when you want to get the command executed  | **String List**  | time: - '13:15:00'  |
| **days**| Select the days a command should be executed  | **String List**  | days: -'MONDAY'  |
| **seconds**| Select the interval a command should be executed  | **Integer**  | seconds: 30  |
| **gender**| Select which gender should execute the command (Console/Operator/Player)  | **String**  | gender: 'operator'  |
| **permission**| This permission will be needed for the player if you select player in gender  | **String**  | permission: 'example.commandtimer'  |
| **onhour**| Enable or not the time tag shown above  | **Boolean**  | onhour: true  |
| **onday**| Select the day a command should be executed  | **Boolean**  | onday: false  |
| **onload**| Only let the command execute on server load  | **Boolean**  | onday: true  |
| **useRandom**| Enables or not the random executer  | **Boolean**  | useRandom: true  |
| **random**| Choose a value to define the % chance that the command will be executed, this is needed so the command can be executed  | **Double**  | random: 0.5  |
| **bungee**| Enable or not the connection with a linked bungeecord server  | **Boolean**  | random: true  |


First, we will present the results again:


| **Case**   | **Graph**   | **Pokemons** | **Time**   | **Agents**  | **Grade**   | **Moves**  |
|------------|-------------|--------------|------------|-------------|-------------|------------|
| 0          | A0          |  1           |  30 sec    |  1          |  152        | 52         |
| 1          | A0          |  2           |  1 min     |  1          |  526        | 188        |
| 2          | A0          |  3           |  30 sec    |  1          |  284        | 85         |
| 3          | A0          |  4           |  1 min     |  1          |  569        | 194        |
| 4          | A1          |  5           |  30 sec    |  1          |  105        | 44         |
| 5          | A1          |  6           |  1 min     |  1          |  472        | 186        |
| 6          | A1          |  1           |  30 sec    |  1          |  79         | 31         |
| 7          | A1          |  2           |  1 min     |  1          |  312        | 155        |
| 8          | A2          |  3           |  30 sec    |  1          |  73         | 35         |
| 9          | A2          |  4           |  1 min     |  1          |  325        | 153        |
| 10         | A2          |  5           |  30 sec    |  1          |  65         | 32         |
| 11         | A2          |  6           |  1 min     |  3          | 1429        | 566        |
| 12         | A3          |  1           |  30 sec    |  1          | 40          | 26         |
| 13         | A3          |  2           |  1 min     |  2          | 217         | 177        |
| 14         | A3          |  3           |  30 sec    |  3          | 115         | 123        |
| 15         | A3          |  4           |  1 min     |  1          | 234         | 117        |

We will notice a few things:

1. Most of our algorithm uses the shortest path algorithm to calculate which Pokemon is best for capturing it. This means that inevitably, cases where there is only one agent and one Pokemon are the most effective cases. That is, all that is left for the agent is to find the most allotted way to Pokemon and from there go to the next Pokemon. There is no decision tree here. One of the interesting things to crack about from this is why there are projects of people whose such trivial cases have been better or worse. It is said that this depends on the manner of the connection between the divisions (Especially to the client). In addition, an overloaded graphical interface complicates the program and slows it down.
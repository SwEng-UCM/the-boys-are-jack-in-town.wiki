# **HOW TO MAKE A DATABASE WORK ON YOUR LOCAL COMPUTER**  

First download the MySQL workbench: https://dev.mysql.com/downloads/workbench/ 
(when you sign up please have a password that you wouldn't mind someone else seeing like john.john123, you'll understand later)

Then go into your localhost.  

Then create a Schema under the name blackjack (this is the database basically):  
![pic](https://github.com/SwEng-UCM/the-boys-are-jack-in-town/blob/hannaszalai/%2377-database/doc%20pics/database.jpg)  

Then create a new query like this: (and press that lightning icon)
![pic](https://github.com/SwEng-UCM/the-boys-are-jack-in-town/blob/hannaszalai/%2377-database/doc%20pics/db2.jpg)  

Now your database is ready, if I or anyone would modify the query we MUST have the latest version here:

```sql
use blackjack;

CREATE TABLE users (
    user_id        INT PRIMARY KEY AUTO_INCREMENT,
    user_wins           INT DEFAULT 0
);

CREATE TABLE achievements (
    achievement_id INT PRIMARY KEY AUTO_INCREMENT,
    name           VARCHAR(100) UNIQUE NOT NULL,
    description    TEXT NOT NULL
);

CREATE TABLE user_achievements (
    user_id        INT NOT NULL,
    achievement_id INT NOT NULL,
    PRIMARY KEY (user_id, achievement_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (achievement_id) REFERENCES achievements(achievement_id) ON DELETE CASCADE
);
```

This class connects the database to our java project but if we don't want to pay (I know we don't) then we can only use it locally. Which means every time we make a change the others won't get notified and they won't have the latest version of our database.
Another thing is that every time you connect to your database you need to insert YOUR password. That's why I said have a simple one because you'll probably forget to delete it after a commit and the entire team will see your password.

```java
package main;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

/*
 * Class for establishing a connection to the database.
 */
public class DatabaseConnection {    
    public static Connection getConnection() throws SQLException {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            return DriverManager.getConnection("jdbc:mysql://localhost:3306/blackjack", "root", "");
        } catch (ClassNotFoundException e) {
            throw new SQLException("Driver not found", e);
        }
    }
}
```
---

Achievement Category ideas:
Basic Progression (Milestones)

* First Win: Reward the player for winning their first game.
* 5 Wins: Reward for winning five games.
* 10 Wins: Reward for winning ten games.
* 100 Wins: Reward for winning 100 games.

High Scores and Betting
* High Roller: Reach a certain score or win amount, like 1000.

Win Streak (3 Wins in a Row): Win three consecutive games.
* Long Win Streak: Win 5 consecutive games.
* Lose Streak: Lose 5 consecutive games (to show resilience).
* Push Streak: Have three consecutive "pushes" (when you tie with the dealer).
Lucky Achievements

Master of Blackjack: Win 100 games with a winning rate of over 75%.
* No Busts in 10 Games: Win 10 games in a row without busting.

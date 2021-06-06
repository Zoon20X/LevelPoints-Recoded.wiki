
# Config Setup
***
## SQL
Sql is very useful for anyone wanting to create a network that uses levels, this doesn't have to be the only option but is mostly used for it.
*Warning using sql does still keep player files due to being a fallback if the sql fails to connect or crashes*
```yaml
MySQL:
  Enabled: false #Change to true to enable, changing this will require a server restart
  Data:
    host: "localhost" #leave as localhost if sql is ran on the same machine
    port: 3306 #port shouldn't change, default is 3306
    database: "" #name of the database you wish to have the data saved
    username: "root" #name of account
    password: "" #password, do not share please censore when sharing files/config
    table: "" #table is the location as where the data is saved in the database
    ssl: false #turn to true if your sql uses ssl, if you do not know if it does or not keep to false
```
## TimedEXP
TimedExp is a global exp buff that runs every specified ticks giving all players online a selected amount that can be configured
```yaml
TimedEXP:
  Global: #option for global exp
    Enabled: false #change to true to enable, requires restart when changing
    Amount: 2.5 #amount of exp that is given when the time is reached
    Time: 200``` #amount of time specified in ticks this example is 10 seconds

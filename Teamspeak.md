## Conditions

* (teamspeak|ts[3]) client %string% is online

* [the] addon is connect[ed] to (teamspeak|ts[3])

## Effects

* (teamspeak|ts[3]) [server] [debug] connect to %string% with user %string% and (login|credentials) %string%, %string% [on query port %integer%]

* (teamspeak|ts[3]) [server] disconnect

* (teamspeak|ts[3]) [server] [send] broadcast [message] %string%

* (teamspeak|ts[3]) [server] kick %client% (due to|because) %string% [from server]

* (teamspeak|ts[3]) [server] tempban %client% (due to|because) %string% for %integer% second[s]

* (teamspeak|ts[3]) [server] ban %client% (due to|because) %string%

* (teamspeak|ts[3]) [server] poke %client% with (message|msg) %string%

* (teamspeak|ts[3]) [server] \[send\] (private|pv) (message|msg) %string% [to] %client%

## Expressions

* (teamspeak|ts[3]) id of %client%

* (teamspeak|ts[3]) description of %client%

* (teamspeak|ts[3]) ip of %client%

* (teamspeak|ts[3]) [client[s]] correspond[ing][s] to ip %string% **OR** (teamspeak|ts[3]) ip[s] correspond[ing][s] to %string%

* (teamspeak|ts[3]) (nickname|nick|name) of %client%

* (teamspeak|ts[3]) client[s] (online[s]|connect[ed])

* client %string%

## Types

* client
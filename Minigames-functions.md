## Events
* [on] arena stop

* [on] arena start

* [on] [player] arena join

* [on] [player] arena leave

## Conditions
* %player% is in (a[n] arena|[a] game)

* %player% is in %arena%

* %arena% is started

## Effects
* create \[a] (minigame|mg) [named] %string% with (command|cmd) %string% and prefix %string%

* start %arena%

* stop %arena%

* make %player% join %arena%

* make %player% leave [current] arena

* create [a[n]] arena [named] %string% with min[imum] [player[s]] %integer%(,| and) max[imum] [player[s]] %integer% (for|in) %minigame%

* broadcast [message] %string% in %arena%

## Expressions
* minigame %string%

* [all] minigames

* [current] minigame of %player% **OR** %player%['s] [current] minigame

* name of %minigame% **OR** %minigame%['s] name

* [all] arenas of %minigame% **OR** %minigame%['s] arenas

* arena %string% in %minigame% **OR** %minigame%['s] arena %string%

* [current] arena of %player% **OR** %player%['s] [current] arena

* command of %minigame% **OR** %minigame%['s] command

* prefix of %minigame% **OR** %minigame%['s] prefix

* lobby of %arena% **OR** %arena%['s] lobby

* minigame of %arena% **OR** %arena%['s] minigame

* name of %arena% **OR** %arena%['s] name

* max[imum] [of player[s]] of %arena% **OR** %arena%['s] max[imum] [of player[s]]

* min[imum] [of player[s]] of %arena% **OR** %arena%['s] min[imum] [of player[s]]

* [player] count of %arena% **OR** %arena%['s] [player] count

* [default] timer of %arena% **OR** %arena%['s] [default] timer

* [all] players (in|of) %arena%

## Types
* arena

* minigame
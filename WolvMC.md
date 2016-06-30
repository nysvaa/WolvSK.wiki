## Events

* [on] wolvmc reload

* [on] wolvmc init effect[s]

## Conditions

* %player% can use block power at %location% [and send message if not]

* %player% can use safe power at %location% [and send message if not]

* race %text% exist[s]

* %player% has finish mission %text%

## Effects

* create mission %text% for race %text%[,] with goal %number%,[ with] description %text%( and with| ,) finish (message|msg) %text%

* create race %text% with prefix %text%[ and][ choose] item %itemstack%

* open change inv[entory] to %player%

* open chhoose inv[entory] to %player%

* save data[s] of %player%

* wolvmc reload

## Expressions

* mission %text% of %player%

* race of %player% **OR** %player%['s] race

* prefix of race %string%

* play[ ]time of %player% **OR** %player%['s] play[ ]time

* missions of race %text%

* goal of [mission ]%text%

* description of [mission ]%string%

* finish (message|msg) of [mission ]%text%

* race for [mission ]%text%

* change[s][ left] of %player% **OR** %player%['s] change[s][ left]

* all race[s]

* c[ustom ]prefix of %player% **OR** %player%['s] c[ustom ]prefix

* cooldown (message|msg) for %integer% sec[ond][s]
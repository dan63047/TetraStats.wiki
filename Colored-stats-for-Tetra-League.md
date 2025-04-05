Can you agree, that just looking at numbers is... dumb? So, with this feature you can instantly tell how well you doing in tetra league. That feature is on by default, you can find it in Settings -> General -> Compare TL Stats with rank averages. You can hover cursor over stat to see average value for your rank.

![изображение](https://github.com/user-attachments/assets/859676b9-6d98-409d-a9f9-c7ca5a8b3bcb)

### Colors
Every metric now gets compared with average value on your percentage rank. To determine, which color give to number, Tetra Stats gets "percentage relative to average value" (basically `playerStat / averageStat` if higher - better or `averageStat / playerStat` if lower - better). 100% means `playerStat == averageStat` Colors goes like this (higher - better):

| Accent | % relative to average |
|--------|-----------------------|
| Purple | More, than 150%       |
| Blue   | 120% - 150%           |
| Green  | 90% - 120%            |
| Yellow | 70% - 90%             |
| Red    | 70% or less           |
| White  | Not Available         |

### Leaderboard position indicator
Additionally, you can turn on Settings -> General -> Show position on leaderboard by stats. A small indicator next to each stat will appear, showing your position on Tetra League leaderboard. If you high enough (№1000 or higher) and you're ranked, you will see precise position on it. That thing also have colors:

| Accent |  LB position  |
|--------|---------------|
| Yellow | First         |
| BlueGrey | Second      |
| Brown  | Third         |
| Blue   | №4 - №9       |
| Green  | №10 - №99     |
| Gray   | №100 or lower |

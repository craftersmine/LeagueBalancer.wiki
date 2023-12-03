## Do you need to generate?
Well, it depends on your playstyle, you can just balance teams, and make them play any champion they want, or you can generate random pool of champions for specific player. It is completely up to you.

## How champions randomized?
First, app requests mastery information from Riot servers, then most played champions gets lowest weight in pool, while champions without mastery gets highest weight, champions in between get weight in between those values depending on their mastery points.

Table of weight generation (for example, if you have champion with 10000000 mastery and champion with 2000000 mastery):
| Champion    | Weight formula                                                                              |
|-------------|---------------------------------------------------------------------------------------------|
| Main / OTP  | `0.6 * 0.95 = ~0.57`                                                                        |
| Has mastery | `(1 - (ChampionMastery / MainMastery)) * 0.95 = (1 - (2000000 / 10000000)) * 0.95  = ~0.76` | 
| Others      | `1 - 0.05 = ~0.95`                                                                          |

After calculations, set amount of champions will be picked depending on their weights.

## How to generate champions?
Just click 
![Get randomized champions for all](https://github.com/craftersmine/LeagueBalancer/assets/11241645/d6bdb195-a635-45ef-8bef-34887983a236) button to generate champions for everyone in the list, or you can reroll or generate champions for selected player in the list using 
![Reroll summoner champions](https://github.com/craftersmine/LeagueBalancer/assets/11241645/093cf45e-9bda-4d8a-8a5a-625ac2269597) button.

You can also set how many champions to generate for every or one player using slider:

![Available pool slider](https://github.com/craftersmine/LeagueBalancer/assets/11241645/bedc1492-0ef0-4021-b4d2-9cf3e2b50fba)

After champions were generated, you can select any player in the list, and see champions that were rolled for this player on the left part of the window:

![Rolled champions](https://github.com/craftersmine/LeagueBalancer/assets/11241645/8211e0ec-d3cc-4220-9b43-7777941d9127)

You can also click 
![Open/Hide champions list in text form](https://github.com/craftersmine/LeagueBalancer/assets/11241645/12a94ef5-ed65-4283-9a7d-a06b793b670f) button to open a prefilled text field where you can copy text from.

You also can click ![Copy all players characters into clipboard](https://github.com/craftersmine/LeagueBalancer/assets/11241645/6b1d9580-0913-450c-b1a2-9587584aae87) button in order to copy all text from this text field in clipboard, even without opening this text field.

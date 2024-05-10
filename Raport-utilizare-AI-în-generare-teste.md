# Raport utilizare AI în generare teste

În realizarea proiectului am utilizat ChatGPT în crearea de noi teste bazate pe strategii oferite de noi dar și altele cu strategii oferite de el însuși. Aceasta a fost utilă în îmbunătățirea și diversificarea testelor deja realizate de noi manual. De asemenea, am comparat testele generate de AI cu cele create de noi pentru a observa dacă există diferențe de performanță.

## Teste generate de AI
### Forgiving Copy Opponent

Acestă strategie implică copierea alegerii din tura trecută a oponentului iar dacă oponentul alege să nu coopereze prima oară îl iertăm, dar a doua oară alegem la fel ca și el. Strategia a fost realizată de ChatGPT.

```
class ForgivingCopyOpponent(BaseStrategy):
    defect_count = 0

    def take_decision(past_events: List[Tuple[bool, bool]]) -> bool:
        if past_events:
            last_opponent_move = past_events[-1][1]
            if last_opponent_move:
                ForgivingCopyOpponent.defect_count = 0
                return True
            else:
                ForgivingCopyOpponent.defect_count += 1
                if ForgivingCopyOpponent.defect_count >= 2:
                    ForgivingCopyOpponent.defect_count = 0
                    return False
                else:
                    return True 
        return True
```


### Pavlov
Strategia Pavlov este acea prin care se alege cooperarea dacă în tura anterioară s-a amandoi au avut aceeași alegere, altfel alege să schimbe strategia.

```
class Pavlov(BaseStrategy):
    def take_decision(past_events: List[Tuple[bool, bool]]) -> bool:
        if past_events:
            last_round = past_events[-1]
            if last_round[0] == last_round[1]:
                return last_round[1]
        return True
```


### Generous Strategy
Strategia aceasta este generată pe baza strategiei:
```
"A generous strategy is a ZD strategy that guarantees that an opponent's average payoff can be lower than the reward payoff only if one's own long term average payoff is even lower. GEN-n guarantees that one's loss relative to the reward is n times one's opponent's. As it turns out, for a PD with the payoffs above, GEN-2=S(1, 9⁄16,1⁄2,1⁄8))."[1]
```

```
class GenerousStrategy(BaseStrategy):
    opponent_defections = 0
    own_defections = 0
    last_action = None

    def take_decision(past_events: List[Tuple[bool, bool]]) -> bool:
        if past_events:
            GenerousStrategy.last_action = past_events[-1][1]
            if not GenerousStrategy.last_action:  # If opponent defected
                GenerousStrategy.opponent_defections += 1
                return False
        return True

    def update_own_defections(own_defection):
        GenerousStrategy.own_defections += own_defection

    def get_next_action() -> bool:
        if GenerousStrategy.own_defections * 2 >= GenerousStrategy.opponent_defections:
            return False
        else:
            return True
```

### Gradual Copy Opponent
Strategia aceasta este generată pe baza strategiei:
```
"TFT with two differences: (1) it increases the string of punishing defection responses with each additional defection by its opponent (2) it apologizes for each string of defections by cooperating in the subsequent two rounds."[1]
```
```
class GradualCopyOpponent(BaseStrategy):
    defection_count = 0
    forgiveness_count = 0

    def take_decision(past_events: List[Tuple[bool, bool]]) -> bool:
        if GradualCopyOpponent.defection_count > 0:
            GradualCopyOpponent.defection_count -= 1
            return False
        elif GradualCopyOpponent.forgiveness_count > 0:
            GradualCopyOpponent.forgiveness_count -= 1
            return True
        elif past_events:
            last_opponent_move = past_events[-1][1]
            if not last_opponent_move:
                GradualCopyOpponent.defection_count += 1
                GradualCopyOpponent.forgiveness_count = 2
                return False
            else:
                return True
        return True
```

### Imperfect Copy Opponent
Strategia aceasta este generată pe baza strategiei:
```
"Imitates opponent's last move with high (but less than one) probability."[1]
```
```
class ImperfectCopyOpponent(BaseStrategy):
    def take_decision(past_events: List[Tuple[bool, bool]]) -> bool:
        if past_events:
            last_opponent_move = past_events[-1][1]
            if random() < 0.9:
                return last_opponent_move
        return True
```

## Comparații între teste
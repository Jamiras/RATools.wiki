When checking to see if an achievement should trigger, the following three things happen in this order:
1) If any `PauseIf` condition is true, the achievement is ignored
    * `PauseIf`s in an Alt group only pause the Alt group. The achievement may still trigger if another Alt group evaluates successfully.
2) If all standard conditions (non-`PauseIf`, non-`ResetIf`) are true, the achievement is triggered
    * If Alt groups are present (OR conditions), the Core group and one or more Alt groups must evaluate to true to trigger the achievement.
3) If any `ResetIf` condition is true, all hitcounts are reset to 0.
    * `ResetIf`s in an Alt group or the Core reset all `HitCount`s (in the Core group and all Alt groups).




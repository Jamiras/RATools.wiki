### A value changes to N X times 
`repeated(X, byte(address) == N) && unless(prev(byte(address) == N))`

The HitCount on the `repeated` condition is incremented in the first frame where the condition is true. As long as the value remains true, the `unless` prevents the achievement from being processed, so the HitCount is not updated further. At the point where the condition is no longer true, the achievement will unpause the process repeats.
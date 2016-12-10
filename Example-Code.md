#Example Code

|Code           |Explanation   |
|---            |---           |
|C              |Gather energy
|C              |Gather energy (lose less energy)
|C              |Gather energy ([3*\<chg> - \<jl>] > 3*[\<chg> - \<jl>])
|JL EH Q100 Q-3 |Check if energy is >= 100, otherwise go back to charge
|TL             |Turn left
|JG ET Q0 Q-5   |Check that there is empty, i.e. 0 energy     
|CLN MD EH Q2   |Clone into there with half of the energy
|JU Q-7         |Restart

Some things to note:
* Each segment starts with a tick code
* Each segment takes 1 Tick to run
* Jumps are relative based on segments, e.g. -5 goes back 5 segments
* Non-alpha characters are ignored
  * Except Q followed by an algebraic expression with '+-*/%()~^&|<>bx'
  * Example Q0b11 << 5 or Q(0x1E ** 2) % 12
* Above code is equivalent to 'CHGCHGCHGJLEHQ100Q-1TLJGETQ0Q-3CLNMDEHQ2JUQ-5'

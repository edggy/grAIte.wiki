#Example Code

|Code           |Explanation   |
|---            |---           |
|C              |Gather energy
|C              |Gather energy (lose less energy)
|C              |Gather energy ([3*\<chg> - \<jl>] > 3*[\<chg> - \<jl>])
|JL EH 100 -3   |Check if energy is >= 100, otherwise go back to charge
|TL             |Turn left
|JG ET 0 -5     |Check that there is empty, i.e. 0 energy     
|S MD EH 2      |Clone into there with half of the energy
|JU -7          |Restart

Some things to note:
* Each sentence starts with a tick code
* Each sentence takes 1 Tick to run
* Jumps are relative based on sentences, e.g. -5 goes back 5 sentences
* Non-alpha characters are ignored
  * Except numbers followed by an algebraic expression with '+-*/%()~^&|<>bx'
  * Example 0b11<<5 or (14**2)%13
  * Separate numbers must be separated by a non valid character (such as space)
* Above code is equivalent to 'CCCJLEH100 -3TLJGET0 -5SMDEH2JU-7'

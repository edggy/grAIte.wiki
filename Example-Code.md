#Example Code

|Code           |Explanation   |
|---            |---           |
|CHG            |Gather energy
|JL EH Q100 -1  |Check if energy is < 100, if so go back to charge
|TL             |Turn left
|JG ET Q0 -3    |Check that there is empty, i.e. 0 energy     
|CLN MD EH Q2   |Clone into there with half of the energy
|JU -5          |Restart
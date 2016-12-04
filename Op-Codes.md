# List of Op Codes
|OP Code |Meaning                   |Input              |Output |Tick               |Cost  |Notes  |
|---     |---                       |--:                |:--    |:-:                |---   |---    |
|**AHX** |Get Abs Position X Here?  |                   |**Z**  |:x:                |      |
|**ATX** |Get Abs Position X There? |                   |**Z**  |:x:                |      |
|**AHY** |Get Abs Position Y Here?  |                   |**Z**  |:x:                |      |
|**ATY** |Get Abs Position Y There? |                   |**Z**  |:x:                |      |
|**AK**  |Attack                    |                   |**ET** |:heavy_check_mark: | *    |Lowers defence
|**CHG** |Charge                    |                   |**EH** |:heavy_check_mark: | -*   |Lowers defence
|**CLN** |Clone/Split               |**Z**              |**B**  |:heavy_check_mark: | *    |see [Cloning](Cloning)
|**DE**  |Defend                    |                   |**EH** |:heavy_check_mark: | *    |Raises defence              
|**DH**  |Get Direction Here?       |                   |**D**  |:x:                |      |
|**DT**  |Get Direction There?      |                   |**D**  |:x:                |      |-1 if no ant
|**EH**	 |Get Energy Here           |                   |**Z**  |:x:                |      |
|**ET**	 |Get Energy There          |                   |**Z**  |:x:                |      |-1 if no ant
|**FDH** |Drop Food Here            |**Z**              |**FH** |:heavy_check_mark: |**Z** |
|**FDT** |Drop Food There           |**Z**              |**FH** |:heavy_check_mark: |**Z** |
|**FEH** |Eat Food Here             |**Z**              |**EH** |:heavy_check_mark: |-**Z**|
|**FET** |Eat Food There            |**Z**              |**EH** |:heavy_check_mark: |-**Z**|
|**FH**  |Get Food Here             |                   |**Z**  |:x:                |      |
|**FT**  |Get Food There            |                   |**Z**  |:x:                |      |
|**FMH** |Move Food Here            |**Z**              |**FH** |:heavy_check_mark: |      |
|**FMT** |Move Food There           |**Z**              |**FT** |:heavy_check_mark: |      |
|**JE**  |Jump Equal                |**Z**, **Z**, **Z**|       |:heavy_check_mark: |      |
|**JG**  |Jump Greater              |**Z**, **Z**, **Z**|       |:heavy_check_mark: |      |
|**JL**  |Jump Less                 |**Z**, **Z**, **Z**|       |:heavy_check_mark: |      |
|**JN**  |Jump Not Equal            |**Z**, **Z**, **Z**|       |:heavy_check_mark: |      |
|**JU**  |Jump Unconditionally      |**Z**              |       |:heavy_check_mark: |      |
|**MA**  |Math Add                  |**Z**, **Z**       |**Z**  |:x:                |      |
|**MBA** |Bitwise And               |**Z**, **Z**       |**Z**  |:x:                |      |
|**MBO** |Bitwise Or                |**Z**, **Z**       |**Z**  |:x:                |      |
|**MBN** |Bitwise Not               |**Z**              |**Z**  |:x:                |      |
|**MBX** |Bitwise Xor               |**Z**, **Z**       |**Z**  |:x:                |      |
|**MD**  |Math Divide (Int Div)     |**Z**, **Z**       |**Z**  |:x:                |      |
|**MM**  |Math Multiply             |**Z**, **Z**       |**Z**  |:x:                |      |
|**MR**  |Math Remainder            |**Z**, **Z**       |**Z**  |:x:                |      |
|**MS**  |Math Subtract             |**Z**, **Z**       |**Z**  |:x:                |      |
|**MX**  |Math Random               |**Z**, **Z**       |**Z**  |:x:                |      |
|**NH**  |Get Agent Name Here       |                   |**Z**  |:x:                |      |
|**NT**  |Get Agent Name There      |                   |**Z**  |:x:                |      |
|**NOP** |No Op                     |                   |       |:heavy_check_mark: |      |
|**NS**  |Set Agent Name            |**Z**              |       |:heavy_check_mark: | *    |
|**PAH** |Add Pheromones Here       |**Z**              |**PH** |:heavy_check_mark: |      |
|**PAT** |Add Pheromones There      |**Z**              |**PT** |:heavy_check_mark: |      |
|**PH**  |Get Pheromones Here       |                   |**Z**  |:x:                |      |
|**PT**  |Get Pheromones There      |                   |**Z**  |:x:                |      |
|**PRH** |Remove Pheromones Here    |**Z**              |**PH** |:heavy_check_mark: |      |
|**PRT** |Remove Pheromones There   |**Z**              |**PT** |:heavy_check_mark: |      |
|**Q**   |A literal number          |                   |**Z**  |:x:                |      |
|**TL**  |Turn Left                 |                   |**DH** |:heavy_check_mark: | *    |
|**TR**  |Turn Right                |                   |**DH** |:heavy_check_mark: | *    |
|**TT**  |Time Travel?              |**Z**              |**B**  |:heavy_check_mark: | *    |
|**X**   |Move                      |                   |**B**  |:heavy_check_mark: | *    |
##Notes:
* **Z** represents an Integer (..., -1, 0, 1, 2, ...)
* **B** represents a Boolean (0/1)
* **D** represents a Direction (-1, 0, 1, 2, 3)
* A cost with a * is to be determined
*  Negative costs gain energy
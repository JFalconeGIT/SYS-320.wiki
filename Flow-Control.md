# Part 1 If/Else and Switches

## Powershell 

`if(Boolean_expression) {
    # Executes if Boolean_expression is true
 }
 elseif(Boolean_expression2) {
    # Executes if Boolean_expression is false,
    # and if Boolean_expression2 is true
 } 
 else { 
    # Executes if all are false
 }`

-eq => checks if equal
-ne => checks if not equal
-gt => greater than 
-ge => greater than or equal to
-lt => less than
-le => less than or equal to

<img width="746" height="291" alt="{DD12876D-813F-46F2-9C39-64286459D7CE}" src="https://github.com/user-attachments/assets/5ebd7afd-ab59-4091-9cf9-dd8b52aece9f" />

# PowerShell checking empty/null

<img width="757" height="383" alt="{2C53EC18-C699-4AD8-A252-A856B05F8B52}" src="https://github.com/user-attachments/assets/ddc2b665-3ed7-45c2-946d-90f968a3aadf" />

# String Comparisons with -like 

<img width="833" height="359" alt="{B4BE8C94-2BF1-4077-BA2A-559CB48E3328}" src="https://github.com/user-attachments/assets/d4659f2a-d321-4c72-aac9-91e6216938b2" />

# Wildcard characters 

* ** = Match 0 or more characters: 
* a* matches aA, ag, and Apple
* a* doesn't match banana

? = match one character in that position:
* ?n matches an, in, and on
* ?n doesn't match ran

`* = match any character as a literal: (not a wildcard character) 
* 12`*4 matches 12*4 
* 12`*4 doesn't match 1234

[] = Match a range of characters: 
* [a-l]ool matches book, cook, and look
* [a-l]ook doesn't match took

[] = Match specific characters
* [bc]ook matches book and cook
* [bc]ook doesn't match hook\

# Regex and -match

-match checks if string contains regex: 

'book' -match 'oo' => returns true 

<img width="605" height="320" alt="{55E729C0-B338-499C-996E-9EB94FB80612}" src="https://github.com/user-attachments/assets/258fd42b-97bb-4ee9-aee3-72d586157ae9" />

-contains checks if a value is in a collection 

<img width="512" height="432" alt="{045F6792-1C1B-4A98-BA56-9FDC03363B33}" src="https://github.com/user-attachments/assets/59c491a3-73a8-4133-85ea-8d47ef80f039" />

***

# Part 2 - Arrays: 

# Array Initialization and Count

@ sign is used to define arrays and collections. Count gives number of elements. 

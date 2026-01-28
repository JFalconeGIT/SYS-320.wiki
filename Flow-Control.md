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

<img width="554" height="287" alt="{1968AA29-F271-4955-8ADA-9B7ED2A68003}" src="https://github.com/user-attachments/assets/d3b8262d-5780-4684-aa7b-4604ceae3d49" />
<img width="533" height="334" alt="{C1ECF869-2358-45AF-839C-1F59E274CAEE}" src="https://github.com/user-attachments/assets/0a0b30cb-58df-4227-be56-3bed3500b520" />

# Array Access 

<img width="841" height="209" alt="{7CED9656-BC0F-423B-8857-B5A977FCB098}" src="https://github.com/user-attachments/assets/0444657f-cc3b-4b07-92f4-dcb486705c6e" />
<img width="579" height="311" alt="{9990F01B-1D9B-4191-8B29-1EC7D801A9D7}" src="https://github.com/user-attachments/assets/26d36b0f-ad63-4779-acd6-03c87cc2fd78" />
<img width="861" height="409" alt="{F03641D1-C1BF-43B3-B3FE-A5E098A32843}" src="https://github.com/user-attachments/assets/d77fa416-5312-494f-a18b-a51103924b40" />

## Array Access and Update 

<img width="591" height="226" alt="{5D95E1B8-5589-4085-BD89-C0F04036CBBC}" src="https://github.com/user-attachments/assets/958f46e2-c146-452f-bf95-e64bb53c14ea" />

# Array -join, -contains, -in: 

<img width="764" height="332" alt="{0241880B-733A-4C3F-8136-B45192051874}" src="https://github.com/user-attachments/assets/c1596453-a89b-430f-9dcc-a9f941bef0e6" />

## [pscustomobject]: 

<img width="613" height="423" alt="{9F0D87F0-14BD-416C-BF9D-4D52C55AAD4F}" src="https://github.com/user-attachments/assets/6375894c-9280-4262-9072-6a5b0d800e3d" />

***

# Part 3 - Functions: 

## Definition:

<img width="852" height="427" alt="{91E75659-035B-4776-9CE0-5B6D318D22FE}" src="https://github.com/user-attachments/assets/40b3a1ac-8cbf-4a19-92ec-61d1fb265322" />

## Function Call: 

<img width="853" height="420" alt="{BF0318F3-0909-4858-B749-57E1CFACEEA8}" src="https://github.com/user-attachments/assets/0d7101fb-838b-4511-b614-c3acc0256a8b" />

## Dot Notation: 

<img width="558" height="112" alt="{06E5ADEE-E510-4162-8305-2929594E47F0}" src="https://github.com/user-attachments/assets/8cb464f5-0b4a-428a-a35d-af5d5d8dc24d" />

What this does is helps call functions from other script files. Then, after dot notation, the functions in the other script files can be used in the current script file. 



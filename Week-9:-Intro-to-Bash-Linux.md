# Bash Comments:

Comment by using the following examples:

<img width="897" height="190" alt="{E53F4D76-EFBA-4D87-A768-B495AF8BA3C0}" src="https://github.com/user-attachments/assets/f0a4881a-06b5-4dec-8e51-e2846128e90a" />

Use comments for creation of tasks in the beginning, before writing any scripts. 

***

# Bash Variables: 

Put shell variables inside quotation marks to ensure they are interpreted correctly by the shell. When using a variable in a shell command or script without quotation marks, the shell will expand the variable, meaning it will replace the variable with its value. Example below: 

<img width="798" height="273" alt="{70A6A4C7-E1C7-4188-8A75-7461894E3620}" src="https://github.com/user-attachments/assets/f81a0acc-26e2-4dc3-96c5-b31444ecc2bd" />

` ' ' ` indicates to use the literal value of the input. Example below: 

<img width="270" height="387" alt="{CF02616D-F838-489E-8D21-E9C6DC071D37}" src="https://github.com/user-attachments/assets/35e5c3be-79e7-4267-a959-deee4ca1a245" />

## Bash Variables Keeping Results:

While assigning values to variables, you cannot have spaces. Each line of the command needs to be touching. The opening and closing parentheses tell bash to run this as a command and save the value as the variable `i`: 

<img width="455" height="150" alt="{D63DC98B-2571-42AB-9F69-896D4B396666}" src="https://github.com/user-attachments/assets/562c7c1e-eea8-4293-b4f1-dc9f72637ed0" />

> We are assigning the variable `i` a value with the = operator without spaces. 

> =$() runs the command inside brackets and returns the result to the variable. 

Examples: 

<img width="884" height="386" alt="{47A097EB-6A1E-4604-94E8-562B7DE1001D}" src="https://github.com/user-attachments/assets/eb589f7f-ab86-4bb2-9cc0-7f4b4e6bfaa8" />

***

# Bash Variable in Execution:

<img width="404" height="196" alt="{32DA155D-27AE-4802-818E-7D7E3DDB2569}" src="https://github.com/user-attachments/assets/ae5f4be3-0016-468e-af16-144099697401" />
<img width="727" height="79" alt="{698A192B-9E5B-4EB6-AD8D-3FBCDB88D749}" src="https://github.com/user-attachments/assets/78b35aa6-7c43-4cb8-a834-47394945b192" />


<img width="399" height="197" alt="{C57A25E2-648C-4887-AD3B-3F403FC3171B}" src="https://github.com/user-attachments/assets/a3f363c6-11e1-4167-8c4a-bbaa4aeccbbd" />
<img width="525" height="65" alt="{6A28EE9E-3081-4D54-8E55-4CB2D42805D4}" src="https://github.com/user-attachments/assets/b80f0756-65b7-457a-8d87-009637b1cc25" />


<img width="740" height="285" alt="{6D08121B-0957-43AE-9393-BD8E1AE10BA8}" src="https://github.com/user-attachments/assets/c1688b4d-09a0-47a9-953f-ae9608d6f7d4" />

***

# Bash User Input: 

`echo` Will print your output on a new line by default. You can omit trailing newlines by using the n option. Read will get user input and save it to `the_input` parameter. 

Examples: 

<img width="561" height="324" alt="{73E99D6C-B565-4CB9-B8AF-079D01C7A065}" src="https://github.com/user-attachments/assets/a16a1403-a53f-4bb1-b8c7-6e3e397c49a0" />
<img width="742" height="86" alt="{96E35A2B-C868-4CB6-8F3B-870011D6B9EE}" src="https://github.com/user-attachments/assets/6625d8cf-9344-4db2-a940-15507354224d" />

***

# Bash If & If File Exists: 

`if` Uses double brackets. Single brackets can be used as well. However, single brackets don't support comparison operators. 

<img width="607" height="130" alt="{877D793A-8A99-403C-AAB4-43C65A27152F}" src="https://github.com/user-attachments/assets/e76ee0b1-be8a-4a49-8559-33539b7e6f07" />
<img width="873" height="207" alt="{C176F441-629A-4BD2-8754-8B4E69BAE19E}" src="https://github.com/user-attachments/assets/402e0a35-f826-47a1-891b-7d00b58c6e15" />

***

# Bash If, ElseIf, Else, and Exits: 

`if` supports the structure: 

* Condition
* Then
* Elif
* Then
* Else
* Fi

<img width="603" height="380" alt="{B95C47F5-0DEC-4606-AB90-369E4E71AAC6}" src="https://github.com/user-attachments/assets/3847ef1f-5fc4-4938-9307-4a5a04463138" />

***

# Command Line Arguments:

<img width="659" height="423" alt="{80D7C10A-C726-43CA-B055-65624A47871C}" src="https://github.com/user-attachments/assets/96022630-d200-4ef4-8292-02956abed059" />

<img width="429" height="221" alt="{6CB4C3AB-5BD9-4609-8F72-D2C7B6F54BF4}" src="https://github.com/user-attachments/assets/23d306be-9a59-48b5-8a86-351753a8e9d5" />
<img width="886" height="135" alt="{3498114F-6496-43CE-8D83-B6AD1417BBC5}" src="https://github.com/user-attachments/assets/50f2ef12-3013-48d6-9b1d-c0dd3daddfd2" />

***
***

# Linux Basic Commands: 

* Sudo - Superuser do

<img width="642" height="235" alt="{48085434-A1BE-4A89-B5DC-577CB213BE2D}" src="https://github.com/user-attachments/assets/9dd6a127-fb68-4bce-a1d8-ec8c86a4b175" />

* pwd - Path of current working directory

<img width="572" height="206" alt="{DB91DFB0-0F68-4B45-A8E2-49A163330B54}" src="https://github.com/user-attachments/assets/a1d64f64-1898-471c-a225-655b5394bac4" />

* cd - Change directory

<img width="539" height="216" alt="{3A14C427-BD2E-4892-B885-CF73CCD57511}" src="https://github.com/user-attachments/assets/d44c740a-9e6b-4104-a35d-a0fc5b457006" />

* Touch - Create an empty file 

* echo - Write

* > - Direction 

* cat - Concatenate

<img width="626" height="132" alt="{C2CA03BE-4D83-48CE-83AF-B414DD99851E}" src="https://github.com/user-attachments/assets/21f672e5-60f9-4639-9ca0-2834e530ffb9" />

* cat > filename.txt - Creates a new file

* cat filename1.txt filename2.txt > filename3.txt - Merges filename1.txt and filename2.txt, and stores the output in filename3.txt

* tac filename.txt - Displays content in reverse order

* ls - Lists files and directories 

* mk - Make directory 

* mv - Move

* cp - Copy

* rm - Remove

* find /home -name notes.txt - Looks for a file called notes.txt within the home directory and its subfolders

* rmdir dirname - Removes a directory

* grep - Lets you find a word by searching through all the texts in a specific file

* | - Pipe command 

<img width="707" height="214" alt="{E980BFD5-908D-4EA8-84A0-97150D5B5B55}" src="https://github.com/user-attachments/assets/c6295a37-5b3f-4b05-9523-a33707d0b459" />

* tail - Displays last 10 lines

EX:

<img width="774" height="137" alt="{1C33D4BF-025A-411D-8464-36972266CCF3}" src="https://github.com/user-attachments/assets/0b242816-a0de-4963-995a-ae0448148f8a" />
<img width="835" height="131" alt="{24A6F2E1-D5C9-43D8-BEA6-5D681BBD96AD}" src="https://github.com/user-attachments/assets/4a0bf8e1-9e9d-46cb-9818-ac87710cab09" />

* head - Displays first 10 lines 

<img width="653" height="321" alt="{E8552720-2B8B-42A2-BDF4-08777485EB02}" src="https://github.com/user-attachments/assets/dc85fac1-4664-4895-b931-f0775ea86c5f" />

* history - Shows the past commands run 

<img width="666" height="214" alt="{5CB05FE3-FC99-4EBE-8123-0B3CD255EA47}" src="https://github.com/user-attachments/assets/c1b08eea-5f17-4a46-9f30-f76c41503938" />

# Overview 

This lab will go over some of the basic powershell commands that we will use throughout the class. The objective is to complete the commands in the instructions to obtain the results that are also shown in the instruction. 

## Part 1 - Networking: 

1. Get IPv4 Address from the Ethernet Interface

2. Get IPv4 Prefix Length from the Ethernet Interface

<img width="494" height="190" alt="{3D23B182-679A-4DFB-B06E-8D243EAE6CD1}" src="https://github.com/user-attachments/assets/6d7d6182-929e-410a-a0d5-960284a5db56" />

The screenshot above shows both the command I used to obtain the IPv4 Address and displays the prefix length from the Ethernet. 

3. Show what classes there is of Win32 library that start with net, 
4. Sort alphabetically 

<img width="613" height="185" alt="{E2B2BF37-DAAB-4037-9DA9-BAC156B59D2B}" src="https://github.com/user-attachments/assets/530c8ef2-04b9-4fdb-ae10-6a0d269b8dd0" />

5. Get DHCP Server IP 
6. Hide the table headers

<img width="917" height="49" alt="{FEF74B3B-244E-4C04-9C6C-3FBAC4FAE176}" src="https://github.com/user-attachments/assets/aa958fb0-e474-476e-ab11-a646101bbda2" />

7. Get DNS Server IPs for Ethernet interface and only display the first one

<img width="849" height="99" alt="{D062F341-9E4A-4B48-86FE-9ADF49A0AFE3}" src="https://github.com/user-attachments/assets/c2d01690-011e-4f1e-8938-6260e89f8411" />

***

## Part 2 - Directory Listings

8. List all files in the working directory 

<img width="756" height="141" alt="{56A49225-10F3-4E80-9327-CD818804D7AF}" src="https://github.com/user-attachments/assets/eb24bd98-4883-48ab-95d2-a1a19b5c5c67" />

9. Create a folder called "outfolder" 

<img width="551" height="214" alt="{70164ADA-4EA7-4050-B4A2-EE039826FAC0}" src="https://github.com/user-attachments/assets/12a0d4c0-2bec-44b8-a6d6-38a3d43269c6" />

<img width="661" height="212" alt="{566FE186-7EE2-4787-927D-7E4D7ABFF918}" src="https://github.com/user-attachments/assets/6b5c2c4b-4bdc-4d20-88b3-d922dc03e8e3" />

10. List all the files in your working directory and save the results to out.csv file in the "outfolder" directory

<img width="763" height="17" alt="{CEA18006-3D45-448F-8859-D58C9E675EF7}" src="https://github.com/user-attachments/assets/e3aafb22-bf77-48a6-ab60-af298036f424" />

<img width="437" height="92" alt="{A78E91A9-100A-4F3B-87FF-2A419AFDD75C}" src="https://github.com/user-attachments/assets/a22c07d0-0729-4dbb-8643-ec3b6fee0b78" />

11. Without changing the directory, find every .csv file and change the extensions to .log, and then recursively display all the files. 

<img width="864" height="104" alt="{1106AE30-D33C-48FB-96A7-88C1AA3F17F6}" src="https://github.com/user-attachments/assets/5faa9f00-fc40-4b97-92bc-2b1ae307b934" />

`Get-ChildItem -Path .` starts the search in the current directory (.).
`-Recurse` ensures that all subdirectories are searched recursively.
`-Include *.csv` filters for only files with the .csv extension.
`-File` ensures only files (not directories) are processed.
`Rename-Item -NewName { $_.BaseName + ".log" }` renames each file found. It uses the BaseName property (name without the extension) and appends the new .log extension. 
# Powershell Cmdlets and Members 

## Powershell Cmdlets

Native powershell commands, not stand-alone executables. Cmdlets perform an action and typically return a Microsoft .NET object. 

Powershell uses a Verb-Noun name pair to name cmdlets. 

The verb identifies the action that the cmdlet performs, and the noun identifies the resource on which the cmdlet performs its action. 

<img width="155" height="87" alt="{05449197-D719-4F8F-B41B-84C17763141C}" src="https://github.com/user-attachments/assets/44cf042c-3e56-4bc3-a2f0-7475fc94047e" />

***

## Cmdlet Properties

Properties are members of the class that contain different data. Different types of objects have different properties. 

To get the properties of an object, use the `Get-Member cmdlet`

The object Process returned from Get-Process cmdlet has a property called `ProcessName` which is a string type property. 

***

## Extended Properties 

**ScriptProperty:** A property defined by script language whose value is the output of a script. 

**AliasProperty:** Defines a new name for an existing property. 

**NoteProperty:** Defines a property that has a static value. 

<img width="855" height="252" alt="{70583BE3-5150-4FD2-ACDF-806ACF9B0D5B}" src="https://github.com/user-attachments/assets/31dd13a3-0f24-49ca-9127-2cf878d569e1" />

[Microsoft Extended Properties](https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/extending-properties-for-objects?view=powershell-7.4)

Do not expect the default view of a cmdlet to include every property. Even the `Get-Process` displays only 7 properties (and extended properties). 

To see the properties you want, you can use `Select`

<img width="785" height="276" alt="{4152D155-78B8-42AB-9DA5-52E090E9C75F}" src="https://github.com/user-attachments/assets/efabade6-b996-4c99-aa15-e7dc5c75e456" />

To list all the properties, use `Select *`

<img width="619" height="470" alt="{46E75C6F-67EC-4176-BB06-3F9ECBA9C402}" src="https://github.com/user-attachments/assets/fd79fc40-ac88-45ee-bd1f-6c0aed0668cf" />

***

## Powershell cmdlet Methods 

A **method** is a set of instructions that specify an action you can perform on the object returned by the cmdlet.

For example, the **Kill Method** for a process object returned by Get-Process cmdlet, terminates a process. 

<img width="449" height="375" alt="{054587E2-9BA7-4EF0-8A9A-6C9EA9A31C02}" src="https://github.com/user-attachments/assets/da16cc21-0413-4365-9d3f-32e2df5f305a" />
<img width="367" height="63" alt="{530CFF3F-0204-4544-906C-756523994497}" src="https://github.com/user-attachments/assets/c9aff2b5-1b5d-4b4b-8c9c-3adc2c00e049" />

A method belongs to an object, not necessarily returned by a cmdlet. Consider the following string object: 

<img width="685" height="135" alt="{9CA27C85-E647-4A9A-9910-8F70B92C6A16}" src="https://github.com/user-attachments/assets/e32e287a-93fe-4e16-833a-751dbc98f845" />

The method "Replace" for the string object "This is CSI-230 course" is executed above. 

Cmdlets return a list of objects. This list on it own has methods and properties such as `Count`

<img width="409" height="153" alt="{8245F2DF-19AC-4066-9162-DF2CF6835F9E}" src="https://github.com/user-attachments/assets/cdbafbc8-fb04-46e6-a761-14e7c360cbcd" />

***

## Powershell Where-Object

Powershell includes the $PSItem variable and its alias, **$_**, as automatic variables in script blocks that process the current object, such as in the pipeline. 

The **$_** automatic variable represents each objects that's passed to the **Where-Object** cmdlet. The first command uses the script book format, the second command uses the comparison statement format. 

<img width="851" height="155" alt="{BD3E0187-0D59-45EB-B965-D7C18049391E}" src="https://github.com/user-attachments/assets/88534804-7de3-4456-a611-87a1013d3547" />

<img width="853" height="380" alt="{B7CC89C8-6E5A-4F29-8DA4-716F2A4FA6E9}" src="https://github.com/user-attachments/assets/117dee74-77a4-43e8-b4fa-0e42456bf013" />

<img width="853" height="479" alt="{E3141151-FD8E-4101-9ADB-4CDEC55BC36A}" src="https://github.com/user-attachments/assets/480c2c51-ffc0-4468-ab0e-48f58c1ace7c" />

***

## Custom Attributes for Output

<img width="849" height="352" alt="{49B49CAC-4A9B-4750-92EE-CFB66EBD2B75}" src="https://github.com/user-attachments/assets/27dc050b-04be-401b-930f-2b890fb9c63d" />

***

## Powershell Switches (- ) 

Powershell has commands for controlling the flow of execution within your scripts. One of those statements is the switch statement. 

<img width="501" height="183" alt="{0307AE1B-84A2-4B23-9A6B-9C978A6473AF}" src="https://github.com/user-attachments/assets/ccbdcf0f-a959-4f9f-863e-4e796b417477" />
<img width="854" height="175" alt="{B0FBDEB8-E0BB-479E-A281-F71C66678AB6}" src="https://github.com/user-attachments/assets/560ebec2-854a-4a30-b0f1-ff2ec24bb0dc" />

**Help Command** 

<img width="850" height="476" alt="{18C39F1C-7F47-4212-BF6D-1B478E837FF3}" src="https://github.com/user-attachments/assets/6415ac97-0790-485e-82ce-80c28edee429" />

<img width="848" height="479" alt="{BB830046-842B-4E66-A2F0-F2189FCC998D}" src="https://github.com/user-attachments/assets/2e71a447-9aa8-40e3-9ed8-5dadf825e9de" />

***

## Turnication 

<img width="852" height="349" alt="{685878CC-9575-44A0-8130-F675D6707AAB}" src="https://github.com/user-attachments/assets/11be61f3-f367-4aef-b9bb-d3bc567811ca" />

Use `Out-String` to turn any objects into string format. There's also the `Out` keyword the ensures a string is correct. 
# 1) Get login and logoff records from Windows Events:

To find how to get specifically logon and logoff information I did some research to find out the path of the command. I found that Logon and off events are logged in system from the Microsoft Windows Logon tool log. 

<img width="809" height="215" alt="{8F94B2F5-A298-415D-8A63-C62CF426FAA4}" src="https://github.com/user-attachments/assets/81243eab-5f4f-4e4f-a739-10d5427efa08" />

[reference](https://www.ninjaone.com/script-hub/view-user-login-history-with-powershell/#:~:text=end%20%7B%7D-,%23Requires%20%2DVersion%205.1%20%3C%23%20.SYNOPSIS%20This%20will%20return,events%20for%20the%20user%20Fred.%20.)

# 2) Next, we need to create an empty array. Loop over each log returned by the `Get-Eventlog` and process the records one by one to form a new custom return object: 

* A) The new object will have 4 properties to display: 
> * Time: TimeGenerated obtained originally from event logs
> * ID: InstanceId obtained originally from event logs
> * Event: Depending on the value of InstanceID it will be Logon or Logoff
> * User: It will be obtained from the ReplacementStrings (an array) obtained originally from event logs

* B) Event logs will be obtained for the last 14 days

<img width="755" height="304" alt="{5713CC2D-B334-4C9A-8C18-98F08ED080C1}" src="https://github.com/user-attachments/assets/10b93054-711e-470e-acfc-ba03e1372eff" />

# 3)  Use System Security Principle SecurityIdentifier to translate the user id to username. Do this on the user property: 


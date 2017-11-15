# References for Account-Picture-W10-AD wiki

## Get Active Directory pictures in Windows 10
http://blog.jocha.se/tech/ad-user-pictures-in-windows-10
Updated: November 9, 2016  | Jocha AB 
I’ve been working on implementing Windows 10 at a company. They wanted to import a photo of all the users to the Active Directory, and have all the other systems pull the pictures from it. I primarily focused on Windows clients, Lync and SharePoint. Our goal is to have Windows 8 and 10 clients pull the pictures from Active Directory to the users local profiles. 
1. Importing the pictures to Active Directory 
2. Create the required scripts
3. Setting up the GPO
4. Setting up the Task schedule
5. Target the GPO 

## Setting the Windows 8 Account Picture from AD
https://blog.jourdant.me/post/ps-setting-windows-8-account-picture-from-ad
13 Jun 2014   |   Jourdan Templeton  
Setting the Account Picture for domain users based on their photo in Active Directory.
Every couple of months I'd come back to this issue, hoping for a solution. Truth is: it can be done. Caveat: it's not perfect. A couple of days ago, I stumbled across an awesome blog post (referenced here) that provided some VB.NET code to implement this method. I prefer PowerShell over compiled code for tasks like this. So I re-wrote the VB.NET code as a PowerShell script. ....
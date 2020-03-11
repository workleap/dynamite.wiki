PowerShell helps you automate your deployment and monitoring processes.

## PowerShell Basics

* Windows PowerShell
    * Basic PowerShell profile
    * [Activate Developer Dashboard](http://www.sharepoint-journey.com/developer-dashboard-in-sharepoint-2013.html) (caveat AJAX requests)
* PowerShell's standard conventions
    * [Approved verbs](http://msdn.microsoft.com/en-us/library/ms714428(v=vs.85).aspx)
    * [Development guidelines](http://msdn.microsoft.com/en-us/library/ms714657(v=vs.85).aspx)
* PowerGUI / PowerShell ISE for development

References:
* [Technet: Using Windows PowerShell](http://technet.microsoft.com/library/dn425048.aspx)
* [Technet Script Center](http://technet.microsoft.com/en-us/scriptcenter/dd742419.aspx)

## SharePoint Management Shell

* Location of the SharePoint PowerShell profile
* Granting SharePoint PowerShell Admin Permissions
    * ```Add-SPShellAdmin -UserName domain\user -Database (Get-SPContentDatabase -WebApplication http://webappurl)```
    * ```Set-ExecutionPolicy``` ([about_Execution_Policy](http://technet.microsoft.com/en-us/library/dd347641.aspx))
* Exercises:
    * Create a new site collection using a specific template
    * List all sites in the farm

References:
* [Technet: Use Windows PowerShell to administer SharePoint 2013](http://technet.microsoft.com/en-us/library/ee806878(v=office.15).aspx)
* [Technet: Index of all SharePoint 2013 cmdlets](http://technet.microsoft.com/en-us/library/ff678226(v=office.15).aspx) - [Alternate index]()
* [Windows PowerShell for SharePoint 2013 learning roadmap](http://technet.microsoft.com/en-us/library/jj937863(v=office.15).aspx)

## Advanced tips

* [*Tokenize* your PowerShell scripts](https://github.com/GSoft-SharePoint/Dynamite/wiki/Templating-your-PowerShell-scripts) to make them portable across environments
* Use [AutoSPInstaller](http://autospinstaller.codeplex.com/) to setup new SharePoint environments automatically
* Install [Gary Lapointe's cmdlets](http://blog.falchionconsulting.com/index.php/downloads/) because they are awesome and he is the man
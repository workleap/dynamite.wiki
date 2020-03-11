Functional overview of SharePoint's capabilities and infrastructure.

##Central Administration

* Services & Service Applications
    * Term Store ([Plan managed metadata in SharePoint Server 2013](http://technet.microsoft.com/en-us/library/ee530389(v=office.15).aspx))
    * Search ([Plan search in SharePoint Server 2013](http://technet.microsoft.com/en-us/library/cc263400(v=office.15).aspx))
    * User Profile Service ([Plan user profiles and identities](http://technet.microsoft.com/en-us/library/jj219651(v=office.15).aspx))
* Monitoring
    * Using ULSViewer
        * [New and improved 2014 ULSViewer](http://blogs.technet.com/b/wbaer/archive/2014/08/22/uls-viewing-like-a-boss-uls-viewer-is-now-available.aspx)
    * How to turn on Verbose logs ([Overview of monitoring in SharePoint 2013](http://technet.microsoft.com/en-us/library/ee748636(v=office.15).aspx))

## Web Applications, Site Collections & Sites

* Alternate Access Mappings & Host-named Site Collection
    * Zones
    * [Authentication Providers](http://technet.microsoft.com/en-us/library/cc262350(v=office.15).aspx)
* How the execution model maps to IIS
    * [More details here](http://msdn.microsoft.com/en-us/library/office/gg552610(v=office.14).aspx#BKMK_SPasASP_IIS)
* Site definitions vs. Web Templates
    * [MSDN blog by Vesa "vesku" Juvonen: SharePoint 2010 and web templates](http://blogs.msdn.com/b/vesku/archive/2010/10/14/sharepoint-2010-and-web-templates.aspx)
* Site collection vs Site
    * Managed paths
    * SPSite == Site Collection
    * SPWeb == Site == Root Web + Sub Webs

References:

* [Blog: A guide to Alternate Access Mappings Basics in SharePoint 2013](http://blog.blksthl.com/2012/12/03/a-guide-to-alternate-access-mappings-basics-in-sharepoint-2013/)
* [Technet Download: The final guide to Alternate Access Mappings](http://gallery.technet.microsoft.com/The-final-guide-to-551bd75b)
* [MSDN Blog: Alternate Access Mappings Explained](http://blogs.msdn.com/b/sharepoint_strategery/archive/2013/05/27/alternate-access-mappings-explained.aspx)
* [Technet: Host-named site collection architecture and deployment \(SharePoint 2013\)](http://technet.microsoft.com/en-us/library/cc424952(v=office.15).aspx)
* [MSDN Blog: Beware crawling the non-Default zone for a SharePoint 2013 Web Application](http://blogs.msdn.com/b/sharepoint_strategery/archive/2013/02/20/beware-crawling-the-non-default-zone-for-a-sharepoint-2013-web-application.aspx)
* [Technet: ADFS setup](http://technet.microsoft.com/en-us/library/hh305235(v=office.15).aspx)

## Farm topology

* Single-server
* Distributed farm: DB + APP + WFE roles
* The SharePoint file system: 
    * 14 + 15 hive: ```C:\Program Files\Common Files\microsoft shared\Web Server Extensions```
    * Virtual Directories: ```C:\inetpub\wwwroot\wss\VirtualDirectories```

References:

* [Technical diagrams for SharePoint 2013](http://technet.microsoft.com/en-us/library/cc263199(v=office.15).aspx)
* [Microsoft SharePoint Server 2013 Architecture](http://zoom.it/c6Yd#full)

## Content Types, Fields and Lists

* Site vs List fields
* Content types
* How to associate multiple content types to a single list

References
* [MSDN: Building Block: Columns and Field Types](http://msdn.microsoft.com/en-us/library/ee535893(office.14).aspx)

## Document Libraries & Pages

* Why avoiding folders is generally a good idea:
    * [Blog: 12 reasons folders in SharePoint are a bad idea](http://sharepointmaven.com/12-reasons-folders-sharepoint-bad-idea/)
    * [Technet blog: Folders Not Necessarily Considered Evil](http://social.technet.microsoft.com/wiki/contents/articles/8680.sharepoint-2010-folders-not-necessarily-considered-evil.aspx)
* [Document versionning](http://office.microsoft.com/en-ca/sharepoint-server-help/enable-and-configure-versioning-for-a-library-HA101853103.aspx) and the simple moderation/approval process


References:
* [Technet: Versioning, content approval, and check-out planning](http://technet.microsoft.com/en-us/library/cc262378(v=office.14).aspx)

## Pages and Web Parts

* Wiki vs Publishing Pages
* Web Part Pages
* [Content Editor Web Part](http://office.microsoft.com/en-ca/sharepoint-foundation-help/using-the-content-editor-web-part-HA101794745.aspx)

References:
* [Blog: Wiki Pages vs Web Part Pages vs Publishing Pages for SharePoint 2010 Intranet Content Pages](http://nikpatel.net/2012/06/08/wiki-pages-vs-web-part-pages-for-sharepoint-intranet-content-pages/)

## Language Packs, the SharePoint MUI (Multilingual User Interface) and Regional Settings

* Language packs drive the language of SharePoint's "chrome" (menu elements, settings pages, etc.)
* When you create a site, you must specify a default language. You can also activate alternate languages (if you have the language pack installed)
* How the user's browser language and User Profile is used to determine which of the alternate languages will be shown
* The MUI is NOT meant for content translation - for this, you must use SharePoint Variations.
* How to translate list titles, content type names and other "content container titles" by toggling between the various MUI languages
* How to activate alternate languages in the Term Store
* Don't confuse the MUI Language and the Regional Settings' locale
    * MUI == Site Languages == Language Packs == en-US + fr-FR == ```CultureInfo.CurrentUICulture```
    * Regional Settings == Locale == en-CA + fr-CA == date and money formats == ```CultureInfo.CurrentCulture```


References:
* [Plan for the multilingual user interface in SharePoint 2013](http://technet.microsoft.com/en-us/library/ff805087(v=office.15).aspx)



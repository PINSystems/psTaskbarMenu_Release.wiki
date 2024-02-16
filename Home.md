<h1>Welcome to the psTaskbarMenu wiki!</h1>
* Current Version: 1.0.1.0 <br/>
* <a href="https://www.pinsystems.com/apps/psTaskbarMenu.aspx">Application Site/Documentation</a> <br/>
* <a href="https://raw.githubusercontent.com/PINSystems/psTaskbarMenu_Release/main/psTaskbarMenu_1.0.1.0_history.txt">Version History</a> <br/>
* <a href="https://github.com/PINSystems/psTaskbarMenu_Release/raw/main/psTaskbarMenu_1.0.1.0_app.zip">Download</a> <br/>
* <a href="https://raw.githubusercontent.com/PINSystems/psTaskbarMenu_Release/main/psTaskbarMenu_1.0.1.0_detail.json">Version Details</a> <br/>
<br/>
<hr/>
<h1>News</h1>
Version 1.0.1.0 has been released. This version includes a substantial upgrade to how application integrity 
is validated. Version details and downloads have moved (link below). psTaskbarMenu now validates the download 
package hash before executing an update. It also includes file validation logic. Application files are hashed 
and those hashes are compared against release file hashes. Along with adding these security features, we 
wanted to change how aplication information is retrieved and updates processed. If for some reason our file 
hosting changes it can be updated via the psTaskbarMenu file. Note: This .xmlini file is included in the 
application folder and subsequently validation logic, so if validation is successful, the original URLs are 
still configured. Validation takes place during upgrade and when the new Validate link is clicked on the 
About user interface.
<br/>
<h2>What does all of this mean?</h2>
psTaskbarMenu verion 1.0.0.14 and below will not update automatically to 1.0.1.0.  
We apologize for the inconvenience, but these updates increase security substantially and are worth the pain.<br/>
<br/>
<h2>How do I upgrade from version 1.0.0.X to 1.0.1.0+</h2>
The easiest way: <br/>
&nbsp;&nbsp;&nbsp;<i>Note: The following describes how to manually update an existing installation </i> <br/>
1. Download the current version <br/>
   &nbsp;&nbsp;&nbsp;Save the zip file to somewhere accessible, like your desktop. <br/>
2. Upzip the downloaded zip file into an empty folder.  Again, probably on your desktop. <br/>
3. Open psTaskbarMenu and go to the Settings UI <br/>
4. Select "App Folder" (lower left) <br/>
   &nbsp;&nbsp;&nbsp;This opens an Explorer window pointing to the folder containing the runninginstance of psTaskbarMenu <br/> 
5. Close psTaskbarMenu (X in upper right corner) <br/>
6. Switch to the application folder window (opened in step 4) <br/>
7. Delete all of the files from the application folder <br/>
8. Copy all of the files from the folder created in step 2 (the new version) to the application folder <br/>
9. Verify that psTaskbarMenu runs <br/>
   &nbsp;&nbsp;&nbsp;The version displayed should match what you downloaded.</br>
10. Go to About in psTaskbarMenu and click Validate. <br/>
If validation succedes, continue with step 11 <br/>
11. Delete the folder created in step 2 <br/>
12. Delete the downloaded zip file <br/> 
<br/>
<h1>Coming Soon...</h1>
* In the near future (v1.0.1.1?) psTaskbarMenu we'll get started researcing code signing.



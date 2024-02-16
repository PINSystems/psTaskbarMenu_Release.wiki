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
is validated. Version detail/validation and downloads have moved (link below). psTaskbarMenu now 
validates the download package hash before executing an update. It also includes file validation logic.  
Application files are hashed and those hashes are compared against release file hashes. 
Along with adding these security features, we wanted to change how aplication information is 
retrieved and updates processed. If for some reason our file hosting changes it can be updated via 
the psTaskbarMenu file. Note: This .xmlini file is included in the application validation logic, 
so if it validates, the original URLs are still configured.

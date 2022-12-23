
1) Install the [.NET Core Hosting Bundle Installer](https://dotnet.microsoft.com/permalink/dotnetcore-current-windows-runtime-bundle-installer) on the server running IIS. This should be the only dependency.

2) Create an AppPool in IIS by right-clicking on Application Pools and choosing Add.  Set it to use "No Managed Code" for the CLR version, and "Integrated" for the Pipeline.

![image](https://user-images.githubusercontent.com/823499/172497879-2ecc4d65-b14f-4722-8735-a6a8973c5ddb.png)

Then set your new app pool to use a domain service account or identity with the appropriate access to run your scripts by right-clicking on it and selecting **Advanced Settings -> Identity**.

3) Unzip the [latest release zip](https://github.com/KennethScott/SpecOps/releases) into a folder on the server.  Then add a new "Application" in IIS by right-clicking on your site (usually Default Web Site), point it to your extracted folder, and set it to use your new AppPool you just created. 

![image](https://user-images.githubusercontent.com/823499/172498092-caa9cf6f-99cf-49f3-b1b5-ea687b4ceb75.png)

Change the Authentication for your new application so that only Windows Auth is checked/enabled.

![image](https://user-images.githubusercontent.com/823499/172498547-394556f2-dd45-4dd8-9d72-59da937def9e.png)
![image](https://user-images.githubusercontent.com/823499/172498472-b1c56e28-8ddd-4f5d-8474-d4f95c327269.png)

 You can Require SSL if you want.

Then just browse to http://yourserver/specops (or https) and see if it comes up.  

Just remember to give yourself access in the appsettings.json file or you'll get a 403 error. You should be able to see the demo script options when it comes up. Then you'd just swap out your own scripts and make the necessary changes to the scriptsettings.json file to configure your scripts.

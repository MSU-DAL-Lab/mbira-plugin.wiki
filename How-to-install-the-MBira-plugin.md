
  Prior to installing MBira you'll need **Kora** installed and running.

 1. Log in to the server where Kora is installed.

 2. In Kora, go to the *Plugins* folder.

 3. Within the *Plugins* folder, run the command svn co http://svn.matrix.msu.edu/svn/mbira_plugin

 4. Log in with your svn credentials.

 5. Run the following commands to create the necessary folders for the plugin:
 mkdir -m 775 tmp/   
 mkdir -m 775 media/  
 mkdir -m 775 images/

 6. In your Kora installation, log in as (admin) or (koraadmin).

 7. On the menu on the left, you now see a *Plugin Settings* option. Click on it. You will see the option “Mbira Activate”. Click on *Activate* once and wait a few seconds. Be patient! Don’t click again. You will eventually see the *Deactivate* button. This means that the plugin was successfully installed and the Mbira menu should now be on the left-hand side.

 8. You should now be able to start using MBira.  


 Next step: [Create a new Project](https://github.com/matrix-msu/mbira-plugin/wiki/Creating-a-new-Project)
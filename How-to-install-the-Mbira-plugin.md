

  Prior to installing MBira you'll need [KORA](http://kora.matrix.msu.edu/promo_index.php) installed and running. If you need help with the installation process, contact your server administrator.


 1. FTP or SSH into the server where you've installed KORA.

 2. Navigate to the **/plugins** folder

 3. Make a copy of pluginsConfig.php.dist, name it pluginsConfig.php, and save it in the same directory.

 4. Edit pluginsConfig.php and fill out the contents. This is the same information that was added to includes/conf.php when installing Kora. You can reference that file.

 5. Within the root of the **/plugins** folder, create a subfolder called **mbira_plugin**

 6. Upload all of the mbira plugin files into that folder.

 7. Using a terminal application, log into the server where you installed KORA.  Navigate to the */mbira_plugin* that you created in step 3 and uploaded the plugin files into in step 4, and run the following commands to create the necessary folders for the plugin:
 
  mkdir -m 775 tmp/

  mkdir -m 775 media/

  mkdir -m 775 images/

 8. In your web browser, navigate to your Kora installation, log in with your admin account (which you created when you originally installed KORA).

 7. On the menu on the left, you now see a *Plugin Settings* option. Click on it. You will see the option “Mbira Activate”. Click on *Activate* once and wait a few seconds. Be patient! Don’t click again. You will eventually see the *Deactivate* button. This means that the plugin was successfully installed and the Mbira menu should now be on the left-hand side.

 8. You should now be able to start using the Mbira authoring plugin.  

We recommend that you install KORA in a subfolder of your domain `www.awesomedomain.com/kora` or `www.myincredibleheritageproject.org/admin`.  That way, your mbira web template (your mbira powered website) can be installed and accessible at the top level of the domain `www.myincredibleheritageproject.org.`

 Next step: [Create a new Project](https://github.com/matrix-msu/mbira-plugin/wiki/Creating-a-new-Project)
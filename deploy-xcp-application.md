## Creating an xCP Application deployment job

The following steps assume you are configuring a "Freestyle project" jenkins job.

Every xCP Application to be deployed is composed by two files:

- Application package (WAR): Environment independent. Contains all xCP artifacts to be deployed.
- Application config (XML) file: One per environment. Contains the values for all parameters defined in the application.

### Step 0 - Prepare SVN Structure

It should be of good practice to have your xCP Application config files, for each environment, next to your SVN code.

![svnstructure](images/svnstructure_deploy.png)

### Step 1 - Set JDK Configuration

Make sure you use a JDK version that matches your XMS Tools requirements. If you try using a 64-bit JDK with XMS-Tools there is a high risk that the deployment will fail.**

Make sure you don't rely on jenkins own java version. Under *Manage Jenkins > Configure System* screen, *JDK* section, you should explicitly configure any JDK that you may require.

![globaljdkconfig](images/globaljdkconfig.png)

Then when configuring your jenkins job, you can set the correct JDK from the previously defined ones.

![jobjdkconfig](images/jobjdkconfig.png)

### Step 2 - Set SVN Configuration

Just set the SVN path containing the xCP Application config file for the environment you want to deploy.

![svnconfig](images/svnconfig_deploy.png)

### Step 3 - Add post-build action

Under the *Post-build Actions* section, click on "Add post-build action" button and select *Publish xCP Application*.

![deployconfig1](images/deployconfig1.png)

Select the correct xCP Environment (you can [create a new one](global-configuration#registering-an-xcp-environment) if necessary) and the WAR and application config location.

![deployconfig2](images/deployconfig2.png)

**Note:** Relying on a generated WAR file, from another project and located under its workspace is not a good idea :)

Press the "Advanced" button and fill the deploy and connection specific configurations.

![deployconfig3](images/deployconfig3.png)

![deployconfig4](images/deployconfig4.png)

You should also configure the *Run Path* to use for the deployment execution. The plugin will use this directory to temporarily store some XMS tools files.

![deployconfig5](images/deployconfig5.png)

**Note:** If you have just upgraded xMS tools then delete the old _./rundeploy_ folder.

All done, you can now run your new Job to deploy your xCP Application!
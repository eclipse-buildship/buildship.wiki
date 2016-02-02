**WORK IN PROGRESS – Please ignore any information on this page until this label is removed.**

# Motivation 

Many Eclipse users still use the Gradle Eclipse integration provided by SpringSource [1] as part of the Spring Tool Suite. But, as Buildship became an eclipse.org project, the STS developers are planning to stop the development of the Gradle integration plugin in favour of Buildship.

The aim of this document is to provide a comparison between the two projects and to give precise steps how to migrate from one toolset to another.

The first section will compare the two plugins. The second one gives an overview on Eclipse when both Buildship and STS Gradle is installed and how to tell the two plugin's contributions apart. The third section will give a detailed list of steps how to migrate from STS to Buildship.

# Features missing from Buildship

There are a few features which is still yet to come to Buildship but already part of the STS plugin. You should consider these differences before starting the migration.

- Run tasks automatically upon project import.
- Allow Buildship settings file to be shared between the developers.
- Import a subset of modules from a multi-module build

The complete list of STS features is available at [2].

# Distinction between the plugin contributions

A common use-case for the migration when both Buildship and STS Gradle is installed in Eclipse at the same time. But since both plugins provide similar UI contributions, it is hard to distinguish which one belongs to what plugin. Here is a short comparison

_File > New > Other..._  
<a href="images/migration/new-project.png"><img src="images/migration/new-project.png" width="300"></a>

_File > Import > Other..._  
<a href="images/migration/import-project.png"><img src="images/migration/import-project.png" width="300"></a>

_Window > Show View > Other..._  
<a href="images/migration/views.png"><img src="images/migration/views.png" width="300"></a>

_Buildship task view and STS task view_  
<a href="images/migration/sts-task-view.png"><img src="images/migration/sts-task-view.png" width="300"></a>
<a href="images/migration/buildship-task-view.png"><img src="images/migration/buildship-task-view.png" width="300"></a>

_Buildship launch shortcut and STS launch shortcut_  
<a href="images/migration/buildship-launch-shortcut.png"><img src="images/migration/buildship-launch-shortcut.png" width="300"></a>
<a href="images/migration/sts-launch-shortcut.png"><img src="images/migration/sts-launch-shortcut.png" width="300"></a>

_Buildship test launch shortcut and STS build launch shortcut_  
TODO

_Buildship run configurations page: Toolbar > Run configurations dropdown > Run Configurations... > Gradle_  
<a href="images/migration/buildship-run-configurations.png"><img src="images/migration/buildship-run-configurations.png" width="300"></a>

_STS run configurations page: Toolbar > External Tools Configurations dropdown > External tools Configurations... > Gradle Build_  
<a href="images/migration/sts-run-configurations.png"><img src="images/migration/sts-run-configurations.png" width="300"></a>

_Buildship and STS Gradle context menu on projects_  
<a href="images/migration/buildship-context-menu.png"><img src="images/migration/buildship-context-menu.png" width="300"></a>
<a href="images/migration/buildship-context-menu.png"><img src="images/migration/buildship-context-menu.png" width="300"></a>

# Migration process

## Basic migration process using clean import

Buildship 1.0.9 provides option to do clean import projects. All the users have to do is use the Buildship import wizard, specify the root project location and perform a clean import. 

Detailed steps to execute migration with clean import
- Install the latest Buildship release. Detailed installation instructions can be found here [3].
- Note the root project location of the project you want to migrate
- Delete the projects from the workspace (without deleting them physically).
- Open the Buildship project import wizard and specify the root project location.
-  Optionally set the advanced options (Used Gradle versions, jvm argument, etc.) and check the project import preview.
- Click _Finish_ to execute the import.
- During the import process Buildship detects that the project already contains Eclipse descriptors. Choose the Overwrite option to perform a clean import.
- Wait for the job to finish and verify the projects if they are properly set up (no build errors, etc).

## Advanced migration process keeping the project descriptors

Some users might have a custom setup which he wants to keep from the original setup, for instance additional local jars are present on the classpath or custom filters are set on the project.

To perform a successful migration the user has have to perform the same migration process described above, but this tim, the eclipse descriptors won't be overwritten. The downside is that the user has to do some manual cleanup at the end of the process. 

Detailed steps to execute migration keeping the project descriptors
- Install the latest Buildship release. Detailed installation instructions can be found here [3].
- Note the root project location of the project you want to migrate
- Delete the projects from the workspace (without deleting them physically).
- Open the Buildship project import wizard and specify the root project location.
-  Optionally set the advanced options (Used Gradle versions, jvm argument, etc.) and check the project import preview.
- Click _Finish_ to execute the import.
- During the import process Buildship detects that the project already contains Eclipse descriptors. Choose the Keep option to preserve the existing project descriptors.
- Wait for the job to finish
- In the project/package explorer disable filtering hidden files.
- For all Eclipse projects open the `.project` file and delete the following line defining the STS Gradle nature: `<nature>org.springsource.ide.eclipse.gradle.core.nature</nature>`
- For all Eclipse projects open the `.classpath` file and
    - ensure that the following line is not present: `<classpathentry exported="true" kind="con" path="org.springsource.ide.eclipse.gradle.classpathcontainer"/>`
- add the following entry under the `<classpath>` node : `<classpathentry kind="con" path="org.eclipse.buildship.core.gradleclasspathcontainer"/>`
- For all projects delete the `.settings/gradle` folder.

# Validation
Either of the migration scenarios should result in list of configured Eclipse projects. Note that Buildship doesn't support partial imports so all modules from the Gradle build will be included in the workspace.



# References

[1] Spring Tool Suite website: https://spring.io/tools  
[2] STS plugin documentation: https://github.com/spring-projects/eclipse-integration-gradle/wiki#documentation  
[3] Buildship installations page: https://github.com/eclipse/buildship/blob/master/docs/user/Installation.md
 
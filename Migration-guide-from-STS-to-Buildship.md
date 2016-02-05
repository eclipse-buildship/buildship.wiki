**WORK IN PROGRESS – Please ignore any information on this page until this label is removed.**

# Motivation

Many Eclipse users still use the Gradle Eclipse integration [provided by SpringSource](https://spring.io/tools) as part of the Spring Tool Suite. But as Buildship became an eclipse.org project, the STS developers are planning to abandon their Gradle tooling (http://docs.spring.io/sts/nan/v372/NewAndNoteworthy.html) and will switch to Buildship.

The aim of this document is to provide a comparison between the two projects and to give precise steps how to migrate from the STS Gradle integration to Buildship.

# Differences between Buildship and STS Gradle

There are a few differences between the tools in terms of features. You should consider these differences before starting the migration.

## Features only supported by Buildship
- **Latest Tooling API**: Each Buildship releases come with the latest [Gradle Tooling API](https://docs.gradle.org/current/userguide/embedding.html) version which provides the best possible IDE experience for the clients.
- **No transient dependencies**: Each project imported into Eclipse has a direct reference to all of its dependencies so that the classpath does not rely on what dependencies other modules export.
- **Execution visualization**: The Executions view provides a visual overview how much time each steps in a build takes.
- **Native test execution**: Users can select a Java cype or method from Java editor or from the Executions view and can launch it as Gradle test. It won't be executed by Eclipse's Junit launcher, instead Gradle will execute the test [via the Tooling API](https://docs.gradle.org/2.6/release-notes#tooling-api-testlauncher).

## Features only supported by STS Gradle
- **Import task execution**: Users can specify tasks to be executed before the project is imported into the workspace ([link](https://github.com/spring-projects/eclipse-integration-gradle/wiki/Gradle-Import-Wizard#use-case-1-execute-cleaneclipse-eclipse-before-importing)).
- **Shareable settings file**: The project import settings  saved in the project folders can be shared between developers ([link, last section](https://github.com/spring-projects/eclipse-integration-gradle/wiki/Gradle-Import-Wizard#enable-dependency-management)).
- **Partial import**: Clients can decide to import only a subset of modules from a multi-module build ([link](https://github.com/spring-projects/eclipse-integration-gradle/wiki/Gradle-Import-Wizard#importing-existing-gradle-projects)).

Please note, that the Buildship team is working hard to implement all missing features.

# Distinction between the plugin contributions

A common use-case for the migration when both Buildship and STS Gradle is installed in Eclipse at the same time. But since both plugins provide similar UI contributions, it is hard to distinguish which one belongs to what plugin. Here is a short comparison:

**Wizards**
<table border="0">
  <tr>
    <td align="center">
New project (<i>File > New > Other...</i>)
    </td>
    <td align="center">
Import project (<i>File > Import > Other...</i>)
    </td>
  </tr>
  <tr>
    <td align="center">
<a href="images/migration/new-project.png"><img src="images/migration/new-project.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/import-project.png"><img src="images/migration/import-project.png" width="300"></a>
    </td>
  </tr>
</table>

**Views selection dialog**
<table border="0">
  <tr>
    <td align="center">
Dialog (<i>Window > Show View > Other...</i>)
    </td>
  </tr>
  <tr>
    <td align="center">
<a href="images/migration/views.png"><img src="images/migration/views.png" width="300"></a>
    </td>
  </tr>
</table>

**Task views**
<table border="0">
  <tr>
    <td align="center">
Buildship task view
    </td>
    <td align="center">
STS task view
    </td>
  </tr>
  <tr>
    <td align="center">
<a href="images/migration/sts-task-view.png"><img src="images/migration/sts-task-view.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/buildship-task-view.png"><img src="images/migration/buildship-task-view.png" width="300"></a>
    </td>
  </tr>
</table>

**Launch shortcut**
<table border="0">
  <tr>
    <td align="center">
Buildship test launch shortcut
    </td>
    <td align="center">
STS launch shortcut
    </td>
  </tr>
  <tr>
    <td align="center">
<a href="images/migration/buildship-launch-shortcut.png"><img src="images/migration/buildship-launch-shortcut.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/sts-launch-shortcut.png"><img src="images/migration/sts-launch-shortcut.png" width="300"></a>
    </td>
  </tr>
</table>

**Run configurations**
<table border="0">
  <tr>
    <td align="center">
Buildship (<i>Toolbar > Run configurations dropdown > Run Configurations... > Gradle</i>)
    </td>
    <td align="center">
STS (<i>Toolbar > External Tools Configurations dropdown > External tools Configurations... > Gradle Build</i>)
    </td>
  </tr>
  <tr>
    <td align="center">
<a href="images/migration/buildship-run-configurations.png"><img src="images/migration/buildship-run-configurations.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/sts-run-configurations.png"><img src="images/migration/sts-run-configurations.png" width="300"></a>
    </td>
  </tr>
</table>

**Context menu**
<table border="0">
  <tr>
    <td align="center">
Buildship project context menu
    </td>
    <td align="center">
STS project context menu
    </td>
  </tr>
  <tr>
    <td align="center">
<a href="images/migration/buildship-context-menu.png"><img src="images/migration/buildship-context-menu.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/sts-context-menu.png"><img src="images/migration/sts-context-menu.png" width="300"></a>
    </td>
  </tr>
</table>

# Migration process

## Basic migration process using clean import

Starting from version 1.0.9 Buildship provides on option to perform a clean project import via the import wizard. Buildship automatically detects if there is an existing project descriptor at the project folder and prompts the user to keep or override these files. Unless there are advanced setting stored in the Eclipse descriptors, users should choose to override the files. Below the detailed steps execute migration using clean import.

1. Install the latest Buildship release. Download locations and instructions are in the [Buildship user documentation] (https://github.com/eclipse/buildship/blob/master/docs/user/Installation.md).
2. Note the root module location of the project you want to migrate.
3. Delete the projects from the workspace (without deleting them physically).
4. Open the Buildship import wizard and specify the root project location.
    * Optionally set the advanced options (Gradle version, JVM argument, etc.) and check the project import preview.
5. Click _Finish_ to execute the import.
6. When prompted choose the _Overwrite_ the Eclipse descriptors option.
7. Wait for the job to finish and verify that all projects have been set up properly. 

<table border="0">
  <tr>
    <td align="center">
<a href="images/migration/clean-migration-1.png"><img src="images/migration/clean-migration-1.png" width="200"></a>
    </td>
    <td align="center">
<a href="images/migration/clean-migration-2.png"><img src="images/migration/clean-migration-2.png" width="200"></a>
    </td>
    <td align="center">
<a href="images/migration/clean-migration-3.png"><img src="images/migration/clean-migration-3.png" width="200"></a>
    </td>
  </tr>
  <tr>
    <td align="center">
<a href="images/migration/clean-migration-4.png"><img src="images/migration/clean-migration-4.png" width="200"></a>
    </td>
    <td align="center">
<a href="images/migration/clean-migration-5.png"><img src="images/migration/clean-migration-5.png" width="200"></a>
    </td>
  </tr>
</table>

## Advanced migration process keeping the project descriptors

Some users might have a custom setup which he wants to keep from the original setup, for instance additional local jars are present on the classpath or custom filters are set on the project.

To perform a successful migration the user has have to perform the same migration process described above, but this tim, the eclipse descriptors won't be overwritten. The downside is that the user has to do some manual cleanup at the end of the process. 

Detailed steps to execute migration keeping the project descriptors

1. Install the latest Buildship release. Detailed installation instructions can be found here [3].
2. Note the root project location of the project you want to migrate
3. Delete the projects from the workspace (without deleting them physically).
4. Open the Buildship project import wizard and specify the root project location.
5.  Optionally set the advanced options (Used Gradle versions, jvm argument, etc.) and check the project import preview.
6. Click _Finish_ to execute the import.
7. During the import process Buildship detects that the project already contains Eclipse descriptors. Choose the Keep option to preserve the existing project descriptors.
8. Wait for the job to finish
9. In the project/package explorer disable filtering hidden files.
10. For all Eclipse projects open the `.project` file and delete the following line defining the STS Gradle nature: `<nature>org.springsource.ide.eclipse.gradle.core.nature</nature>`
11. For all Eclipse projects open the `.classpath` file and
    * ensure that the following line is not present: `<classpathentry exported="true" kind="con" path="org.springsource.ide.eclipse.gradle.classpathcontainer"/>`
12. add the following entry under the `<classpath>` node : `<classpathentry kind="con" path="org.eclipse.buildship.core.gradleclasspathcontainer"/>`
13. For all projects delete the `.settings/gradle` folder.

# Validation

Either of the migration scenarios should result in list of configured Eclipse projects. Note that Buildship doesn't support partial imports so all modules from the Gradle build will be included in the workspace.

# Uninstall STS Gradle

If none of your projects use the STS Gradle integration anymore, then you might want to uninstall the STS plugin itself. Removing features from Eclipse is a bit hidden, but it can be done with with the following steps.
- Open the Eclipse about page.
    - On Linux/Windows: _Menu > Help > About Eclipse_.
    - On Mac: _Menu > Eclipse > About Eclipse_.
- Click the _Installation Details_ button
- On the _Installed Software_ page select the Gradle IDE and click _Uninstall_.
- Click _Finish_ in the new dialog.
- Restart Eclipse when asked.

<table border="0">
  <tr>
    <td align="center">
About Eclipse menu entry
    </td>
    <td align="center">
About Eclipse dialog
    </td>
    <td align="center">
Installated software
    </td>
    <td align="center">
Uninstall software dialog
    </td>
    <td align="center">
Restart Eclipse
    </td>
  </tr>
  <tr>
    <td align="center">
<a href="images/migration/uninstall-1.png"><img src="images/migration/uninstall-1.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/uninstall-2.png"><img src="images/migration/uninstall-2.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/uninstall-3.png"><img src="images/migration/uninstall-3.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/uninstall-4.png"><img src="images/migration/uninstall-4.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/uninstall-5.png"><img src="images/migration/uninstall-5.png" width="300"></a>
    </td>
  </tr>
</table>

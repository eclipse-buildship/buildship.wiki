# Motivation

Gradle provides tooling integration capabilities which can be used to execute and monitor builds as well as to query the details of the build. 

There are two major Gradle plugins for Eclipse: one created by SpringSource as part of the [Spring Tool Suite](https://spring.io/tools) and one called Buildship developed by Gradle Inc. Since Buildship became an eclipse.org project, the SpringSource developers are planning to [phase out](http://docs.spring.io/sts/nan/v372/NewAndNoteworthy.html) their tooling and switch to Buildship.

The purpose of this document is to provide a comparison between STS Gradle and Buildship and to give precise steps on how to migrate from one tool to another.

# Differences between Buildship and STS Gradle

There are a few differences between the tools in terms of features. You should consider them before starting the migration.

## Features only supported by Buildship
- **Deep Gradle integration**: Buildship has a highly optimized integration with Gradle through the best usage of the IDE-integration interface called the [Tooling API](https://docs.gradle.org/current/userguide/embedding.html). Besides, Buildship is one of the key drivers of the Tooling API development.
-- **Full transitive closure of dependencies**: Each project imported into Eclipse has a direct reference to all of its dependencies so that the classpath does not rely on what dependencies other modules export. This always happens automatically, without any manual configuration.
- **Project configuration**: Buildship automatically updates the Eclipse project configuration when the user issues a refresh. This way the IDE project and the Gradle module configuration stays as close as possible.
- **Execution visualization**: The [Executions view](https://github.com/eclipse/buildship/blob/master/docs/user/Overview.md#task-execution-progress) provides a visual overview of the build, the hierarchy of steps and the execution times.
- **Native test execution**: Users can select a Java class or method from Java editor or from the Executions view and can launch it as Gradle test. It won't be executed by Eclipse's JUnit launcher but instead Gradle will [execute](https://github.com/eclipse/buildship/blob/master/docs/user/Overview.md#test-execution) the test via the Tooling API [test launcher](https://docs.gradle.org/2.6/release-notes#tooling-api-testlauncher) functionality.

## Features only supported by STS Gradle
- **Import task execution**: Upon project import if a project configuration needs to be adjusted with Gradle tasks, users can [specify them](https://github.com/spring-projects/eclipse-integration-gradle/wiki/Gradle-Import-Wizard#use-case-1-execute-cleaneclipse-eclipse-before-importing) in the import wizard.
- **Shareable settings file**: To have the same project setup across machines, the project import settings (saved in the project folders) can be [shared](https://github.com/spring-projects/eclipse-integration-gradle/wiki/Gradle-Import-Wizard#enable-dependency-management) between developers.
- **Partial import**: In case of a large project clients can decide to [import only a subset of modules](https://github.com/spring-projects/eclipse-integration-gradle/wiki/Gradle-Import-Wizard#importing-existing-gradle-projects) from a multi-module build.
- **Binary dependency substitution**: Multiple builds can be included in the same workspace, and if one build has a dependency matching to a module in the other build, then the jar dependency is replaced with a reference to the module.
- **Task-driven configuration**: By disabling dependency management, projects can be configured through executing tasks and refreshing project metadata from the disk.
- **Task quick launcher**: The tasks can be revealed and executed from a quick launcher dialog which is accessible from the projects' context menu or with the ctrl+alt+shift+r shortcut.
- **Annotation processing**: The [JDT annotation processor is configured](http://docs.spring.io/sts/nan/v364/NewAndNoteworthy.html) when the `spring-boot-configration-processor` is present on a project's classpath. This helps the users when they work on spring-boot applications.

Some of the above listed features of STS will soon be available in Buildship.

# Distinction between the plugin contributions

A common use-case for the migration is when Buildship and STS Gradle are both installed in Eclipse. Since both plugins provide similar UI contributions, it is hard to distinguish which one belongs to what plugin. Here is a short comparison:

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
<a href="images/migration/buildship-task-view.png"><img src="images/migration/buildship-task-view.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/sts-task-view.png"><img src="images/migration/sts-task-view.png" width="300"></a>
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

Starting from version 1.0.9 Buildship provides an option to perform a clean project import via the import wizard. Buildship automatically detects if there are existing project descriptors in the project folders and prompts the user to keep or override them. Unless there are advanced setting stored in the Eclipse descriptors, you should choose to override the files. If you have to keep them, then some manual cleanup is needed.

## Migration steps

1. Install the latest Buildship release. Download locations and instructions are in the Buildship [user documentation] (https://github.com/eclipse/buildship/blob/master/docs/user/Installation.md).
2. Note the root module location of the project you want to migrate.
3. Delete the projects from the workspace without physically removing them from the file system.
4. Open the Buildship import wizard and specify the root project location.
    * Optionally set the advanced options (Gradle version, JVM argument, etc.) and check the project import preview.
5. Click _Finish_ to execute the import.
6. When prompted, choose **Overwrite** Eclipse descriptors to perform a clean import, or choose the **Keep** option to preserve the plugin configuration.
7. Disable the hidden file filter in the Project/Package Explorer view.
8. For all projects, delete the `.settings/gradle` folder (it contains configuration data from STS Gradle).

<table border="0">
  <tr>
    <td align="center">
Project location in preferences
    </td>
    <td align="center">
Remove project from workspace
    </td>
    <td align="center">
Import wizard
    </td>
    <td align="center">
Keep project descriptors
    </td>
  </tr>
  <tr>
    <td align="center">
<a href="images/migration/clean-migration-2.png"><img src="images/migration/clean-migration-2.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/clean-migration-3.png"><img src="images/migration/clean-migration-3.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/clean-migration-4.png"><img src="images/migration/clean-migration-4.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/clean-migration-5.png"><img src="images/migration/clean-migration-5.png" width="300"></a>
    </td>
  </tr>
</table>

If you kept the existing Eclipse project descriptors, then change the following files in all workspace projects:
* _.project_ file:  
    * delete the STS Gradle nature definition: `<nature>org.springsource.ide.eclipse.gradle.core.nature</nature>`
* _.classpath_ file:  
    * delete the Gradle classpath container if exists: <br/>`<classpathentry exported="true" kind="con" path="org.springsource.ide.eclipse.gradle.classpathcontainer"/>`
    * add the Gradle classpath container to all Java project: <br/>`<classpathentry kind="con" path="org.eclipse.buildship.core.gradleclasspathcontainer"/>`

<table border="0">
  <tr>
    <td align="center" colspan="2">
Show hidden files in Package Explorer view
    </td>
    <td align="center" colspan="2">
Show hidden files in Project Explorer view
    </td>
  </tr>
  <tr>
    <td align="center">
<a href="images/migration/package-explorer-1.png"><img src="images/migration/package-explorer-1.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/package-explorer-2.png"><img src="images/migration/package-explorer-2.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/project-explorer-1.png"><img src="images/migration/project-explorer-1.png" width="300"></a>
    </td>
    <td align="center">
<a href="images/migration/project-explorer-2.png"><img src="images/migration/project-explorer-2.png" width="300"></a>
    </td>
  </tr>
</table>

# Uninstalling STS Gradle

If none of your projects use the STS Gradle integration anymore, then it is recommended to uninstall the STS plugin. Removing features from Eclipse is a bit hidden, but it can be done with with the following steps.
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

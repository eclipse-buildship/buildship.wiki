**WORK IN PROGRESS – Please ignore any information on this page until this label is removed.**

# Motivation

Many Eclipse users still use the Gradle Eclipse integration provided by SpringSource as part of the [Spring Tool Suite](https://spring.io/tools). But as Buildship became an eclipse.org project, the STS developers are planning to [abandon](http://docs.spring.io/sts/nan/v372/NewAndNoteworthy.html) their Gradle tooling and will switch to Buildship.

The aim of this document is to provide a comparison between STS Gradle and Buildship and to give precise steps how to migrate from one tool to another.

# Differences between Buildship and STS Gradle

There are a few differences between the tools in terms of features. You should consider them before starting the migration.

## Features only supported by Buildship
- **Latest Tooling API**: Each Buildship releases come with the latest [Gradle Tooling API](https://docs.gradle.org/current/userguide/embedding.html) version which provides the best possible IDE experience for the clients.
- **No transient dependencies**: Each project imported into Eclipse has a direct reference to all of its dependencies so that the classpath does not rely on what dependencies other modules export.
- **Execution visualization**: The Executions view provides a visual overview of the build, the hierarchy of steps and the execution times.
- **Native test execution**: Users can select a Java class or method from Java editor or from the Executions view and can launch it as Gradle test. It won't be executed by Eclipse's Junit launcher but instead Gradle will execute the test via the Tooling API [test launcher](https://docs.gradle.org/2.6/release-notes#tooling-api-testlauncher) functionality.

## Features only supported by STS Gradle
- **Import task execution**: Users can [specify](https://github.com/spring-projects/eclipse-integration-gradle/wiki/Gradle-Import-Wizard#use-case-1-execute-cleaneclipse-eclipse-before-importing) tasks to be executed before the project is imported into the workspace.
- **Shareable settings file**: The project import settings saved in the project folders can be [shared](https://github.com/spring-projects/eclipse-integration-gradle/wiki/Gradle-Import-Wizard#enable-dependency-management) between developers.
- **Partial import**: Clients can decide to [import](https://github.com/spring-projects/eclipse-integration-gradle/wiki/Gradle-Import-Wizard#importing-existing-gradle-projects) only a subset of modules from a multi-module build.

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

Starting from version 1.0.9 Buildship provides on option to perform a clean project import via the import wizard. Buildship automatically detects if there is an existing project descriptor at the project folder and prompts the user to keep or override these files. Unless there are advanced setting stored in the Eclipse descriptors, users should choose to override the files. Below the detailed steps to execute migration using clean import.

1. Install the latest Buildship release. Download locations and instructions are in the Buildship [user documentation] (https://github.com/eclipse/buildship/blob/master/docs/user/Installation.md).
2. Note the root module location of the project you want to migrate.
3. Delete the projects from the workspace without physically removing them from the file system.
4. Open the Buildship import wizard and specify the root project location.
    * Optionally set the advanced options (Gradle version, JVM argument, etc.) and check the project import preview.
5. Click _Finish_ to execute the import.
6. When prompted choose the **Overwrite** Eclipse descriptors option.
7. Wait for the job to finish and verify that all projects have been set up properly. 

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

## Advanced migration process using existing project descriptors

It might be a requirement to keep the Eclipse project descriptors. The import wizard still can be used, only at the last step the user should select the option to keep the descriptors. The downside is that some manual cleanup has to be done after the import finishes. Below the detailed steps how to execute the migration without overwriting the project descriptors.

1. Follow step 1 to 5 from the previous section.
2. When prompted choose the **Keep** Eclipse descriptors option.
8. Wait for the import job to finish.
9. Disable the hidden file filter in the Project/Package Explorer view.
10. For all workspace projects change the files as follows:
    * _.project_ file:  
        * delete the STS Gradle nature definition: `<nature>org.springsource.ide.eclipse.gradle.core.nature</nature>`
    * _.classpath_ file:  
        * delete the Gradle classpath container if exists: <br/>`<classpathentry exported="true" kind="con" path="org.springsource.ide.eclipse.gradle.classpathcontainer"/>`
        * add the Gradle classpath container to all Java project: <br/>`<classpathentry kind="con" path="org.eclipse.buildship.core.gradleclasspathcontainer"/>`
    * _.settings_ folder:  
        * delete the `.settings/gradle` subfolder.

Example Eclipse project descriptors after the migration:  
_.project_

	<?xml version="1.0" encoding="UTF-8"?>
	<projectDescription>
		<name>toolingmodel</name>
		<comment>Project toolingmodel created by Buildship.</comment>
		<projects>
		</projects>
		<buildSpec>
			<buildCommand>
				<name>org.eclipse.jdt.core.javabuilder</name>
				<arguments>
				</arguments>
			</buildCommand>
			<buildCommand>
				<name>org.eclipse.buildship.core.gradleprojectbuilder</name>
				<arguments>
				</arguments>
			</buildCommand>
		</buildSpec>
		<natures>
			<nature>org.eclipse.buildship.core.gradleprojectnature</nature>
			<nature>org.eclipse.jdt.core.javanature</nature>
		</natures>
		<filteredResources>
			<filter>
				<id>1454943824221</id>
				<name></name>
				<type>26</type>
				<matcher>
					<id>org.eclipse.ui.ide.multiFilter</id>
					<arguments>1.0-projectRelativePath-matches-false-false-build</arguments>
				</matcher>
			</filter>
			<filter>
				<id>1454943824228</id>
				<name></name>
				<type>26</type>
				<matcher>
					<id>org.eclipse.ui.ide.multiFilter</id>
					<arguments>1.0-projectRelativePath-matches-false-false-.gradle</arguments>
				</matcher>
			</filter>
		</filteredResources>
	</projectDescription>


_.classpath_

	<?xml version="1.0" encoding="UTF-8"?>
	<classpath>
		<classpathentry kind="src" path="src/main/java">
			<attributes>
				<attribute name="FROM_GRADLE_MODEL" value="true"/>
			</attributes>
		</classpathentry>
		<classpathentry kind="con" path="org.eclipse.jdt.launching.JRE_CONTAINER/org.eclipse.jdt.internal.launching.macosx.MacOSXType/Java SE 8 [1.8.0_65]"/>
		<classpathentry kind="con" path="org.eclipse.buildship.core.gradleclasspathcontainer"/>
		<classpathentry kind="output" path="bin"/>
	</classpath>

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

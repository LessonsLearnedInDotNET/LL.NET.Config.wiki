If you have configuration items that are used in many different projects, it is often much more convenient to create a custom configuration section using the methods shown in the [SystemConfiguration project](https://github.com/LessonsLearnedInDotNET/LL.NET.Config/tree/master/src/SystemConfiguration) and create a common configuration that is kept in a common class library. For the sake of keeping `SlowCheetah` separation from System.Configuration lesson, I've put the common `offense.config` file in it's own project: [CommonConfigFileWithSlowCheetah](https://github.com/LessonsLearnedInDotNET/LL.NET.Config/tree/master/src/CommonConfigFileWithSlowCheetahTransform). 

Note: The purpose of `SlowCheetah` will be explained on a separate wiki page.

Once you've created a configuration file, you can link it to whichever projects require it. In our case, we have a [Configuration.Tests](https://github.com/LessonsLearnedInDotNET/LL.NET.Config/tree/master/src/Configuration.Tests) project that is going to test the deserialization and transformation of the custom configuration section we've created.

You can link a configuration file to another project by completing the following steps;
 1. Right click on the project that requires the configuration file (in our case, that is `Configuration.Tests`).
 2. Hover over `Add` and selected `Existing Item...`.
 3. Navigate to the folder containing the common configuration file.
 4. You may need to click the file type filter and select `All Files(*.*)` to see the configuration file in the `Add Existing Item` window.
 5. Click once on the common configuration file to select it.
 6. Click on the down arrow on the right side of the `Add` button in the `Add Existing Item` window.
 7. Select `Add as Link`

You will notice that you can now see the common configuration file in the `Solution Explorer` under the project. If you open the the file, it is actually opening the common configuration file. You can only open the configuration file from one location at a time. If you try to select a common configuration file from another project where it is linked, you'll notice that your `Solution Explorer` will jump back to the location where it was already open from. Edits to the common configuration file can be made from anywhere.

**How do I map the linked configuration file to the `app.config` of the current project?**

After you add a linked file, you'll need to tell your `app.config` how to find it. Instead of containing the custom configuration section specification directly, you're going to add the `<configSection>` entry defining the configuration section, and then point it to another source:

	<?xml version="1.0" encoding="utf-8" ?>
	<configuration>

	  <configSections>
		  <section name="Offense" type="SystemConfiguration.TeamConfiguration.OffensiveRosterConfiguration.Offense, SystemConfiguration" />
	  </configSections>
		
	  <Offense configSource="offense.config" />
	  
	</configuration>
### What is SlowCheetah?

SlowCheetah is a tool that allows you to create XML transforms for any type of XML configuration file. For standard .NET projects, configuration transforms have been available for Web projects for some time. SlowCheetah provides the ability to create configuration transforms for any XML configuration file in any project.

The SlowCheetah extension is available [here](https://visualstudiogallery.msdn.microsoft.com/69023d00-a4f9-4a34-a6cd-7e854ba318b5). You can install it using the `Extensions and Updates` manager in Visual Studio, as well. After installing, you can right click on any configuration file and select `Add Transform` and `SlowCheetah` will generate transform templates for each of the build configurations available for the containing project. Rules and syntax for transformation can also be found at the extension page linked above.

### SlowCheetah and Linked Configuration Files

As mentioned in the `Linking Configuration Files` section, you can link common configuration files from other projects. If you want to link a configuration file that has transforms, perform as follows:

 1. Verify that the project that you will be linking the configuration file to has the build configurations for transforms that it will require. Project build configurations can be managed for the entire solution by right clicking on the solution and selecting `Configuration Manager`. For each active solution configuration, configure the corresponding build configuration for the project in question. If this is a new project, and you have custom build configurations, you will need to add the custom build configurations to the project by select `<New...>` in the project `Configuration` column dropdown.
 2. After you have setup the build configurations for the project, link the configuration file to the project using the steps specified in the [Linking Configuration Files](https://github.com/LessonsLearnedInDotNET/LL.NET.Config/wiki/Linking-Configuration-Files) wiki page.
 3. Right-click on the linked configuration file and click `Add Transforms`. SlowCheetah is smart enough to recognize if the configuration file already has transforms that match the build configurations set up for your current project and will import them accordingly.


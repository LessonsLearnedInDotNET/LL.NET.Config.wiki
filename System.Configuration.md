### LL.NET.SystemConfiguration Project

This project provides an example for creating custom configuration sections in your app.config file. In additional, validation can be performed on configuration values when they are extracted from the app.config.

### XML Structure And Terminology

	<configuration>
		<configSections>
			<section name="ConfigurationSection1" type="Full.Path.To.Class.ClassName, Project.Name"/>
		</configSections>
		<ConfigurationSection1>
			<ConfigurationElement1 Attribute1="value1" />
			<ConfigurationElement2 Attribute1="value1" Attribute2="value2" />
		</ConfigurationSection1>
	</configuration>

We will add a `section` node to `configSections` that defines our new custom configuration section. The nodes above also use the name of the `System.Configuration` base classes we will use:
* `ConfigurationSection`
* `ConfigurationElement`

We will also see `ConfigurationProperty` which is used to define the name and other descriptions of the Elements and Attributes we create with class properties.

### What are the classes?

**`Program`** - Entry point where we retrieve the configuration from `app.config`

**`FootballTeam`** - a static singleton class that initializes and validates configuration classes on first access

**`Offense`** - a class that derives from `ConfigurationSection`. Properties in this class inherit from `ConfigurationElement`.

**`OffensiveLinePositions`** - a class that derives from `ConfigurationElement`. Properties in this class represent attributes of this element

**`QuarterbackPositions`** - a class that derives from `ConfigurationElement`. Properties in this class represent attributes of this element

### Whats happening?

[Open this link in a new tab to follow along in the repository as we review.](https://github.com/larrynburris/LessonsLearnedIn.NET/tree/master/src/LL.NET.SystemConfiguration/LL.NET.SystemConfiguration)

Let's first look at `Program`:

    _offensiveLineRoster = FootballTeam.OffensiveRoster.OL;

As mentioned before, `FootballTeam` is our static access class for configuration. Since this is our first access, it will perform an initialization. Let's go to the `FootballTeam` class to see whats happening there:

	public static Offense OffensiveRoster
	{
		get
		{
			if (_config == null)
			{
				Init();
			}
			return _config;
		}
	}

On first access, _config will be null, so Init() will be called:

            _config = (Offense)ConfigurationManager.GetSection("OffenseConfig");
            if (_config == null)
                throw new ApplicationException("No OffenseConfig section in config");

The ConfigurationManager is used to import a section from configuration by name. In this case we are importing "OffenseConfig", which we'll see later maps to a configuration section with the same properties as the `Offense` class. It is possible to pass a string to `GetSection()` which does not map to a section defined. In this case, null is returned. We perform a null check and throw an exception if necessary.

Note: the following code is used for verifying that properties of `ConfigurationSection` derived class that are marked with `IsRequired = true` have a value. The validation behavior is not inherited by `ConfigurationElement` property definition, as discussed [here](http://stackoverflow.com/a/2492170).

            foreach (PropertyInformation propertyInformation in _config.ElementInformation.Properties)
            {
                var complexProperty = propertyInformation.Value as ConfigurationElement;
                if (complexProperty == null)
                    continue;
                if (propertyInformation.IsRequired && !complexProperty.ElementInformation.IsPresent)
                    throw new ApplicationException(string.Format("ConfigProperty: [{0}] is required but not present", propertyInformation.Name));
            }

Ok, so from a high level view, we see how we are extracting the configuration information from `app.config`. Let's have a look at `Offense`, which inherits from `ConfigurationSection`. 

	public class Offense : ConfigurationSection
    {
        [ConfigurationProperty("OffensiveLine", IsRequired = true)]
        public OffensiveLinePositions OL
        {
            get { return (OffensiveLinePositions)base["OffensiveLine"]; }
        }

        [ConfigurationProperty("Quarterbacks", IsRequired = true)]
        public QuarterbackPositions Qb
        {
            get { return (QuarterbackPositions)base["Quarterbacks"]; }
        }
    }

Ok, so lingo can get sticky here. Let's be clear. `Offense` inherits from `ConfigurationSection`, so the **class properties** of `Offense` will represent other classes that inherit from `ConfigurationElement`. Above each property, we have the `ConfigurationProperty` attribute, that defines the name of the `ConfigurationElement` that will be used in XML, and whether or not it is required. Questions? Have a look at the XML picture at the top and compare to this if its still a little confusing. Also, notice that we are describing the value of the node we are looking for in XML, and then casting it to the C# equivalent class.

Now, lets go one more level down and look at how a `ConfigurationElement` class is defined. Open `OffensiveLinePositions`.

	public class OffensiveLinePositions : ConfigurationElement
    {
        [ConfigurationProperty("LeftTackle", IsRequired = true)]
        public string LeftTackle
        {
            get { return (string)base["LeftTackle"]; }
        }
		
		//More properties...
		
	}

Again, with the terminology. We have the `ConfigurationProperty` property attribute, definining with the `Attribute` on the XML element will be called. Just like before, we are telling the base class to find the `Attribute` with the value specified, and cast it as a string. You can do further casting or validation here if you wish. Note: these class properties are effected by the validation behavior of `IsRequired = true`. The functionality shown in the `FootballTeam` class was applied to the class properties in `Offense`.

Finally, XML:

	<?xml version="1.0" encoding="utf-8" ?>
	<configuration>
	  <configSections>
		<section name="OffenseConfig" type="LL.NET.SystemConfiguration.Configuration.OffensiveRoster.Offense, LL.NET.SystemConfiguration" />
	  </configSections>
	  <startup>
		<supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5.2" />
	  </startup>
	  <OffenseConfig>
		<Quarterbacks
		  Starter="need this guy"
		  Backup1="probably need this guy"
		  Backup2="lets drop this guy" />
		<OffensiveLine
		  LeftTackle="tackle left"
		  LeftGuard="guard left"
		  Center="center"
		  RightGuard="guard right"
		  RightTackle="right tackle"
		  Reserve1="not required 1"
		  Reserve2="cut him and save some money" />
	  </OffenseConfig>
	</configuration>
  
* Start by adding the new `<section>` to `<configSections>` You may need to add the `<configSections>` node, as well.
* Specify a value for name on `<section>` which will be used as section base node ie. `<section name="OffenseConfig">`
* Specify a value for type on `<section>` which tells `ConfigurationManager` what class the section correlates with.
* Fill in the full path including class name, followed by the library name in the `type` field.
* Create a node inside the `<configuraton>` node with the same name as the value specified in `<section>` corresponding to the `ConfigurationSection` derived class
* Add a new node for each `ConfigurationElement` derived class, the value used to define the node should match the value specified in the ConfigurationProperty attribute
* Add keys to the element node that correspond to the values specified for each class property within the corresponding ConfigurationElement derived class
# DataSourceService Category
* **DataSourceAttribute** - Define a Data Source
```c#
[assembly: DataSource(
    typeof(Saraff.Twain.DS.Screen.ScreenDataSource),
    Country = TwCountry.BELARUS,
    Language = TwLanguage.RUSSIAN,
    MaxConnectionCount = 64)]
```
* **SupportedGroupsAttribute** - Define a Supported Groups for a Data Source
```c#
[SupportedGroups(TwDG.Image)]
public abstract class ImageDataSource:DataSource {
```


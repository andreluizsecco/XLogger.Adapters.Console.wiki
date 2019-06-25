## Installing

To get started, install the package.

#### Nuget
```
Install-Package XLogger.Adapters.Console
```

#### .NET CLI
```
dotnet add package XLogger.Adapters.Console
```

## How to Use

You can use this adapter standalone, but if you are using .NET Core / ASP.NET Core consider using the extensions mentioned [here](https://github.com/andreluizsecco/XLogger/wiki#extensions), they make it easier to use XLogger in conjunction with the native Logging API.

### Options

The following options are available:

| Option | Description | Default Value |
| ------ | ----------- | ------------- |
| **LogLevel** | Specifies the minimum level to log. | Information level (2) |
| **OnDemand** | Defines whether the adapter will work only on demand (true) or will work also integrated with the ASP.NET Core logging pipeline (false). | false |
| **OutputFormat** | Sets the output format of the messages.<br/><br/> * The variables availables are: **@DateTime**, **@LogLevel**, **@Data**, **@Exception** and **NewLine**.<br/> * The **NewLine** variable is intended for line wrap and can be used multiple times.<br/> * Each variable must be contained in curly braces (Example: **{@LogLevel}** or **{NewLine}**).<br/> * Only the **@DateTime** variable contains additional format and should be used based on this example: **{@DateTime:yyyy-MM-dd HH:mm:ss:fff}**. | {@DateTime} [{@LogLevel}] {@Data} {@Exception} |


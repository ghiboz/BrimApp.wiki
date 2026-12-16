# Writing a plugin

A Brim plugin is a .NET 10 **WPF class library** that implements one interface, `IBrimPlugin`, from **Brim.Plugins.dll**. Interfaces and a complete sample are public, in the [`plugins`](https://github.com/ghiboz/BrimApp/tree/main/plugins) folder of the BrimApp repository: open `plugins/BrimPlugins.sln`, and start from [`samples/Brim.Plugin.Stocks`](https://github.com/ghiboz/BrimApp/tree/main/plugins/samples/Brim.Plugin.Stocks).

## The project

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <Product>Stocks</Product>        <!-- shown when Brim asks to turn it on -->
    <Company>Mario Rossi</Company>
  </PropertyGroup>
  <ItemGroup>
    <!-- Brim has its own copy: do not ship it (Private=false). -->
    <Reference Include="Brim.Plugins" HintPath="path\to\Brim.Plugins.dll" Private="false" />
  </ItemGroup>
</Project>
```

(The sample uses a `ProjectReference` to `plugins/Brim.Plugins` instead: clone BrimApp and you have both.)

## The plugin

```csharp
using System.Windows;
using System.Windows.Controls;
using Brim.Plugins;

public sealed class HelloPlugin : IBrimPlugin
{
    private IPluginHost _host = null!;

    public string Id => "mariorossi.hello";   // unique, never changes
    public string Name => "Hello";            // tooltip and Settings
    public string Glyph => "\uE76E";          // a "Segoe Fluent Icons" character
    public string Author => "Mario Rossi";
    public double PanelWidth => 320;

    public string? IconBadge => null;          // short text on the button, or null
    public event Action? IconBadgeChanged;     // raise it when IconBadge changes

    public void Start(IPluginHost host) => _host = host;   // once, at startup

    public FrameworkElement CreatePanel() => new TextBlock   // every time the panel opens
    {
        Text = "Hello from a plugin!",
        Style = (Style)Application.Current.FindResource("PanelTitle"),
    };

    public void Stop() { }                     // when Brim closes
}
```

A public class with a constructor without parameters; one dll can contain more than one plugin.

## What Brim gives you: `IPluginHost`

| Member | |
|---|---|
| `DataFolder` | a folder of your own for settings and data (`%LOCALAPPDATA%\Brim\Plugins\Data\<Id>`) |
| `Http` | a shared `HttpClient`: do not dispose it |
| `BrimVersion` | the version of Brim |
| `OpenUrl(url)` | opens a link in the browser |
| `Log(message)` | a line in `%LOCALAPPDATA%\Brim\Plugins\plugins.log` |

## Looking like Brim

The panel can use Brim's styles by key, with `{StaticResource …}` in XAML or `Application.Current.FindResource("…")` in code:

| Key | For |
|---|---|
| `PanelTitle`, `PanelText` | the title and the text of a panel |
| `ItemText`, `ItemMeta`, `HintText` | a row of a list, its details, small hints |
| `AccentButton`, `ChipButton`, `SmallIconButton` | the main button, the other buttons, icon buttons |
| `FieldBox`, `SearchBox`, `PanelCheckBox` | text fields (placeholder in `Tag`), checkboxes |
| `TextPrimary`, `TextSecondary`, `TextTertiary`, `AccentBrush`, `AlertBrush`, `Divider`, `HoverBackground` | colors |
| `TextFont`, `IconFont` | fonts |

## Rules

- Everything runs on **Brim's UI thread**: do network and files asynchronously (`await`).
- An exception in `CreatePanel` is shown in the panel; the others end up in the log. Brim goes on.
- The plugin API has a version (`PluginApi.Version`, now 1): a plugin built for a higher one is not loaded by an older Brim.
- Install: the dll (and its libraries) in a **Plugins** folder, see [Plugins](Plugins). The sample copies itself to `%LOCALAPPDATA%\Brim\Plugins` when built in Debug.

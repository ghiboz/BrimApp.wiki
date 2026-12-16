# Plugins

Plugins are extra tools made by others (or by you): for example the stock market, a status page, a shortcut to your company's tools. Each one is a **dll**; Brim shows it as a button **at the bottom of the bar, below a separator**, with its own panel, like the built-in tools.

## Adding one

1. Put the plugin's dll in one of the two **Plugins** folders:
   - **next to Brim.exe** (e.g. `Documents\Brim\Plugins`);
   - **for your Windows user**: `%LOCALAPPDATA%\Brim\Plugins` (handy if Brim is in a folder you can't write to).

   Either the dll alone (`Plugins\Stocks.dll`) or, if it comes with other libraries, its own folder with the same name (`Plugins\Stocks\Stocks.dll` and the rest).
2. Start Brim again (quit it from the notification area menu and open it).
3. Brim asks: **"Brim found a new plugin… Turn it on?"**. Say **Yes** only if you know where it comes from.

> A plugin is a program that runs **inside Brim, with the same access to your PC**. Brim asks again if the dll changes (a new version, or a file replaced).

## Settings → Plugins

- The plugins found, with author, version and file; the **checkbox turns each one on or off** (when Brim starts again).
- If a plugin can't be loaded, the reason is written under it.
- **Next to Brim.exe** / **For this user** open the two folders.
- **How to write a plugin** opens [Writing a plugin](Writing-a-plugin).

If a plugin misbehaves, its errors end up in `%LOCALAPPDATA%\Brim\Plugins\plugins.log`; an error in its panel is shown in the panel, without stopping Brim.

## The sample: Stocks

The [BrimApp repository](https://github.com/ghiboz/BrimApp/tree/main/plugins) has a sample plugin, **Stocks** (`plugins/samples/Brim.Plugin.Stocks`): the stocks you choose (e.g. `ENI.MI`, `AAPL`, `FTSEMIB.MI`) with price and change of the day from Yahoo Finance (delayed, for information only), refreshed every 5 minutes; the change of the first one is on its button.

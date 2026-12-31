---
title: Save Data
description: Store settings, high scores and progress as JSON files in the per-user application data folder with ISaveData, including key rules, error handling and configuration
---

# Save Data

`ISaveData` stores small pieces of game data between runs: settings, high scores, level progress, a player profile. Each value is saved under a key and written as a JSON file. Writes are atomic, so a crash or power loss in the middle of a save never leaves a half-written file behind, and a missing or corrupt file loads as a default you provide.

```csharp
public class Profile
{
	public int HighScore { get; set; }
	public int LevelsCleared { get; set; }
}

_saves.Save("profile", new Profile { HighScore = 1200, LevelsCleared = 3 });

var profile = _saves.Load("profile", new Profile());
```

`ISaveData` is registered as a singleton by `AddBrine2D`. Inject it into a scene, behavior or system through the constructor.

---

## Saving and Loading

This scene loads settings when it starts and writes them back when it exits. `TrySave` is used so a full disk or a read-only folder does not crash the game.

```csharp
public class SettingsData
{
	public float MusicVolume { get; set; } = 0.8f;
	public bool Fullscreen { get; set; }
}

public class OptionsScene : Scene
{
	private readonly ISaveData _saves;
	private SettingsData _settings = new();
	private bool _lastSaveFailed;

	public OptionsScene(ISaveData saves) => _saves = saves;

	protected override Task OnLoadAsync(CancellationToken ct, IProgress<float>? progress = null)
	{
		_settings = _saves.Load("settings", new SettingsData());
		return Task.CompletedTask;
	}

	protected override void OnExit()
	{
		_lastSaveFailed = !_saves.TrySave("settings", _settings);
	}
}
```

Use `TryLoad` when you need to tell a first run apart from saved data:

```csharp
if (_saves.TryLoad<Profile>("profile", out var profile))
	ShowContinueButton(profile);
else
	ShowNewGameButton();
```

---

## ISaveData

| Member | Description |
|--------|-------------|
| `Save<T>(key, value)` | Writes the value, replacing any existing one. Throws `IOException` or `UnauthorizedAccessException` when the write fails |
| `TrySave<T>(key, value)` | Same as `Save`, but returns `false` when the write fails with an `IOException` or `UnauthorizedAccessException` instead of throwing |
| `TryLoad<T>(key, out value)` | Returns `true` when a value was read. Returns `false` when nothing is saved under the key or the file cannot be read as `T` |
| `Load<T>(key, defaultValue)` | Returns the saved value, or `defaultValue` when the file is missing or cannot be read |
| `Exists(key)` | `true` when a file exists for the key |
| `Delete(key)` | Deletes the file. Returns `false` when nothing was saved under the key |

`TrySave` is a default interface method that calls `Save` and catches those two exception types. `JsonSaveData`, the built-in implementation, overrides it to also write a warning to the log. An invalid key still throws `ArgumentException` from `TrySave`, because a bad key is a bug in your code and not something that happens at runtime on a player's machine.

---

## Keys

A key becomes a file name (`profile` is saved as `profile.json`), so keys are checked against the Windows file name rules on every platform. A save folder copied from Linux or macOS to Windows keeps working, and the other way around.

A key is rejected with `ArgumentException` when it:

- is null, empty or only whitespace (a null key throws `ArgumentNullException`)
- is `.` or `..`
- contains any of `< > : " / \ | ? *`
- contains a control character (code 0 to 31)
- ends with a dot or a space
- is a reserved device name, with or without an extension: `CON`, `PRN`, `AUX`, `NUL`, `COM1` to `COM9`, `LPT1` to `LPT9`. The check ignores case, so `con` and `Con.backup` are rejected too

Because `/` and `\` are rejected, a key cannot place a file in a subfolder. Use a prefix instead, such as `slot1-profile`.

---

## Where Files Go

By default saves go to a folder named after the entry assembly inside the platform's application data folder. That is `%AppData%\MyGame` on Windows, and whatever .NET reports for `Environment.SpecialFolder.ApplicationData` on Linux and macOS. Configure it through `Brine2DOptions.Saves`:

```csharp
builder.Configure(options =>
{
	options.Saves.ApplicationName = "MyGame";
});
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Directory` | `string?` | `null` | Folder for save files. `null` uses the per-user folder. A relative path is resolved against the current directory |
| `ApplicationName` | `string?` | `null` | Name of the default folder. `null` uses the entry assembly name, and `Brine2D` when there is none. Ignored when `Directory` is set |
| `SerializerOptions` | `JsonSerializerOptions?` | `null` | JSON settings for reading and writing. `null` uses indented output with public fields included |

The folder is created on the first save. Files always use the `.json` extension. To find the folder at runtime, cast the service to `JsonSaveData` and read its `Directory` property.

See [Configuration](../getting-started/configuration.md#save-options) for the full options list.

---

## JSON Settings

`System.Text.Json` does the work, so the usual rules apply: public properties are saved, and `[JsonIgnore]` and `[JsonPropertyName]` work as expected. The defaults indent the output and include public fields, which makes saves easy to read and edit while you develop.

```csharp
builder.Configure(options =>
{
	options.Saves.SerializerOptions = new JsonSerializerOptions
	{
		WriteIndented = false,
		IncludeFields = true,
		Converters = { new JsonStringEnumConverter() }
	};
});
```

!!! note
	A `SerializerOptions` you set replaces the defaults completely. If your save types use public fields, set `IncludeFields = true` again.

---

## Tests and Headless Mode

`ISaveData` does not depend on a window, renderer or audio device, so it works the same in headless mode. Point `Directory` at a throwaway folder in tests so they do not touch real saves:

```csharp
builder.Configure(options =>
{
	options.Headless = true;
	options.Saves.Directory = Path.Combine(Path.GetTempPath(), "mygame-test-saves");
});
```

You can also construct `new JsonSaveData(new SaveOptions { Directory = path })` directly. The optional second argument is an `ILogger<JsonSaveData>`.

To store saves somewhere else, such as a cloud service, implement `ISaveData` and register it after `AddBrine2D`. The built-in implementation is registered with `TryAddSingleton`, and the last registration wins when the service is resolved.

---

## Things to Know

- A corrupt file, a file that does not match `T`, and a file containing the JSON value `null` all load as the default. `JsonSaveData` writes a warning to the log for the first two. `Exists` only checks that the file is there, so it returns `true` for a corrupt file.
- `TrySave` catches `IOException` and `UnauthorizedAccessException` only. A serialization failure, such as a circular reference or a type `System.Text.Json` cannot handle, still throws.
- `Delete` does not catch anything. It throws when the file exists but cannot be deleted.
- A save writes to `<key>.json.tmp` and then moves it over the old file. Two threads saving the same key at the same time share that temp file, so serialize those calls yourself.
- Whether keys that differ only by case (`Profile` and `profile`) name the same file depends on the file system. Pick one casing and keep to it.
- Saves are plain, readable JSON. They are not encrypted or signed, and a player can edit them.

---

## Related

- [Configuration](../getting-started/configuration.md): all option groups, including `Saves`
- [Dependency Injection](dependency-injection.md): how services are registered and injected
- [Persistence](../ecs/persistence.md): saving and restoring a whole entity world
- [What's New in 2.0](../whats-new/v-2.0.md)

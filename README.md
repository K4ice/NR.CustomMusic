# Custom Music for NIGHT-RUNNERS

Add your own music to the in-game music player of **NIGHT-RUNNERS**.
Drop `.mp3` / `.ogg` / `.wav` files into a folder — they play in the garage, on the streets, at meetspots and in races, right alongside the original soundtrack, with the usual crossfades and the *Now Playing* popup.

> **Game version:** 3.4.6 (Private Alpha) · **Loader:** BepInEx 6 IL2CPP be.794 **with three DLLs replaced** (see [Installation](#installation))
>
> For game 3.1.9 and 3.1.11 use [version 1.0.0](../../releases/tag/v1.0.0).

🎵 **Want to pick tracks by hand?** Get [Phone Track Picker](https://github.com/K4ice/NR.PhoneTrackPicker) — a track list on the in-game phone that includes your custom music.

[Русская версия ниже](#русский)

---

## Features

- Your tracks are added as real tracks of the in-game player — skip, crossfade, shuffle and *Now Playing* all work as usual
- Choose which playlists get your music: `Cruise`, `Meetspot`, `Garage`, `Race`, `RaceWin`, `RaceLoss`, `MainMenu`, `Loading`
- Optional: **replace** the original soundtrack completely
- Tracks are kept compressed in memory, so a large playlist does not eat your RAM
- No game files are modified

## Installation

1. Install **BepInEx 6 (IL2CPP, x64)**, build **be.794**: <https://builds.bepinex.dev/projects/bepinex_be>
   Unzip it into the game folder (next to `NIGHT-RUNNERS PRIVATE ALPHA.exe`). Do not launch the game yet.
2. **Replace three DLLs in `BepInEx/core`.** Game 3.4.6 uses a new metadata format (v112) that the Cpp2IL bundled with be.794 cannot read. Take the files from the official Cpp2IL packages (a `.nupkg` is a regular zip: rename it or open it with 7-Zip):

   | Package | File to copy into `BepInEx/core` |
   |---|---|
   | [samboy063.cpp2il.core.2022.1.0-development.1785.nupkg](https://nuget.samboy.dev/v3/package/samboy063.cpp2il.core/2022.1.0-development.1785/samboy063.cpp2il.core.2022.1.0-development.1785.nupkg) | `lib/netstandard2.0/Cpp2IL.Core.dll` |
   | [samboy063.libcpp2il.2022.1.0-development.1785.nupkg](https://nuget.samboy.dev/v3/package/samboy063.libcpp2il/2022.1.0-development.1785/samboy063.libcpp2il.2022.1.0-development.1785.nupkg) | `lib/net6.0/LibCpp2IL.dll` |
   | [stablenamedotnet.0.1.0-development.1785.nupkg](https://nuget.samboy.dev/v3/package/stablenamedotnet/0.1.0-development.1785/stablenamedotnet.0.1.0-development.1785.nupkg) | `lib/netstandard2.0/StableNameDotNet.dll` |

   A BepInEx build newer than be.794 may already include this; then skip this step.
3. Launch the game once without mods and wait for the menu. The first launch takes about a minute.
4. Download `NR.CustomMusic-x.y.z.zip` from [Releases](../../releases) and unzip it into the game folder.
5. Put your music into the `CustomMusic` folder in the game folder.
6. Launch the game.

The final layout:

```
NIGHT-RUNNERS PRIVATE ALPHA.exe
BepInEx/
  plugins/
    NR.CustomMusic/
      NR.CustomMusic.dll
CustomMusic/
  Artist - Title.mp3
  ...
```

**Track names** are taken from file names. The original soundtrack uses the `title - artist` style, so naming your files the same way keeps the *Now Playing* popup consistent.

## Configuration

After the first launch, edit `BepInEx/config/nr.custommusic.cfg`:

| Setting | Default | Description |
|---|---|---|
| `MusicFolder` | `CustomMusic` | Folder with your tracks. Relative paths start from the game folder. |
| `Playlists` | `Cruise,Meetspot,Garage,Race` | Which playlists get your tracks (comma separated). |
| `ReplaceOriginal` | `false` | `true` = only your tracks play in the selected playlists. |
| `Weight` | `1` | Chance of a track being picked in shuffle (original tracks use 1). |
| `Verbose` | `false` | Detailed logging for troubleshooting. |

## Troubleshooting

Open `BepInEx/LogOutput.log` and look for lines starting with `[Custom Music]`.

- **`Found 0 track(s)`** — the music folder is empty or the files have an unsupported extension.
- **`Failed to load '...'`** — the file is broken or in an unsupported format; re-encode it to `.ogg` or `.mp3`.
- **Nothing from the mod in the log** — BepInEx is not installed correctly (wrong build, or Mono instead of IL2CPP).

## Building from source

Requirements: .NET SDK 6+ and the game with BepInEx launched at least once (it generates `BepInEx/interop`).

```
copy GameDir.props.example GameDir.props   # then set your game path inside
dotnet build
```

The DLL is copied into the game's `BepInEx/plugins/NR.CustomMusic` automatically. `package.ps1` builds the release zip.

All code that depends on the game's internals lives in `GameBridge.cs` — that's the file to check after a game update.

## How it works

Each file is loaded into a Unity `AudioClip` and registered as a regular `MusicTrackEntry` in the game's `MusicLibrary` with its own `TrackId`. The loaded clip is placed directly into the cache of the game's resource loader, so when the player asks for the track it gets the clip instead of going to Addressables. No Harmony patches are used.

## License

[MIT](LICENSE). This is an unofficial fan mod, not affiliated with the developers of NIGHT-RUNNERS. Do not upload copyrighted music together with the mod.

---

## Русский

Мод добавляет твою музыку во встроенный плеер **NIGHT-RUNNERS**. Кидаешь `.mp3` / `.ogg` / `.wav` в папку — треки играют в гараже, на улицах, на митспотах и в гонках вместе с родным саундтреком, с переходами и всплывающим *Now Playing*.

> **Версия игры:** 3.4.6 · **Загрузчик:** BepInEx 6 IL2CPP be.794 **с заменой трёх DLL** (см. «Установка»)
>
> Для игры 3.1.9 и 3.1.11 нужна [версия 1.0.0](../../releases/tag/v1.0.0).

🎵 **Хочешь выбирать треки вручную?** Поставь [Phone Track Picker](https://github.com/K4ice/NR.PhoneTrackPicker): список треков прямо на телефоне в игре, твоя музыка в нём тоже есть.

### Установка

1. Скачай **BepInEx 6 (IL2CPP, x64)**, сборку **be.794**: <https://builds.bepinex.dev/projects/bepinex_be>. Распакуй в папку игры (рядом с `NIGHT-RUNNERS PRIVATE ALPHA.exe`). Игру пока не запускай.
2. **Замени три DLL в `BepInEx/core`.** В игре 3.4.6 новый формат метаданных (v112), а Cpp2IL из be.794 его не читает. Файлы возьми из официальных пакетов Cpp2IL (`.nupkg` — обычный zip: переименуй или открой в 7-Zip):

   | Пакет | Какой файл положить в `BepInEx/core` |
   |---|---|
   | [samboy063.cpp2il.core.2022.1.0-development.1785.nupkg](https://nuget.samboy.dev/v3/package/samboy063.cpp2il.core/2022.1.0-development.1785/samboy063.cpp2il.core.2022.1.0-development.1785.nupkg) | `lib/netstandard2.0/Cpp2IL.Core.dll` |
   | [samboy063.libcpp2il.2022.1.0-development.1785.nupkg](https://nuget.samboy.dev/v3/package/samboy063.libcpp2il/2022.1.0-development.1785/samboy063.libcpp2il.2022.1.0-development.1785.nupkg) | `lib/net6.0/LibCpp2IL.dll` |
   | [stablenamedotnet.0.1.0-development.1785.nupkg](https://nuget.samboy.dev/v3/package/stablenamedotnet/0.1.0-development.1785/stablenamedotnet.0.1.0-development.1785.nupkg) | `lib/netstandard2.0/StableNameDotNet.dll` |

   В сборках новее be.794 это может быть уже исправлено, тогда этот шаг не нужен.
3. Один раз запусти игру без модов и дождись меню. Первый запуск идёт около минуты.
4. Скачай `NR.CustomMusic-x.y.z.zip` из [Releases](../../releases) и распакуй в папку игры.
5. Положи свою музыку в папку `CustomMusic` в папке игры.
6. Запускай игру.

Название трека берётся из имени файла. Родные треки подписаны как `название - исполнитель` — если называть файлы так же, всё будет выглядеть единообразно.

### Настройки

Файл `BepInEx/config/nr.custommusic.cfg` (появляется после первого запуска):

- `MusicFolder` — папка с треками (по умолчанию `CustomMusic` в папке игры);
- `Playlists` — в какие плейлисты добавлять: `Cruise, Meetspot, Garage, Race, RaceWin, RaceLoss, MainMenu, Loading`;
- `ReplaceOriginal` — `true`, чтобы играли только твои треки;
- `Weight` — шанс выпадения трека при перемешивании (у родных треков 1);
- `Verbose` — подробный лог.

### Если не работает

Смотри `BepInEx/LogOutput.log`, строки `[Custom Music]`:
- `Found 0 track(s)` — папка пустая или формат не поддерживается;
- `Failed to load` — файл битый, пережми его в `.ogg` или `.mp3`;
- от мода в логе ничего нет — BepInEx установлен неправильно (не та сборка или Mono вместо IL2CPP).

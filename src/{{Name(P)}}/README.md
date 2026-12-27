# {{Author(P)}}.{{Name(P)}}

{{Description}}

[![Build Status](https://github.com/{{Github}}/{{Name(P)}}/actions/workflows/release.yml/badge.svg)](https://github.com/{{Github}}/{{Name(P)}}/actions/workflows/release.yml)
[![Checks](https://github.com/{{Github}}/{{Name(P)}}/actions/workflows/checks.yml/badge.svg)](https://github.com/{{Github}}/{{Name(P)}}/actions/workflows/checks.yml)
[![NuGet](https://img.shields.io/nuget/v/{{Author(P)}}.{{Name(P)}})](https://www.nuget.org/packages/{{Author(P)}}.{{Name(P)}})
[![Latest Release](https://img.shields.io/github/v/release/{{Github}}/{{Name(P)}})](https://github.com/{{Github}}/{{Name(P)}}/releases/latest)

## Features

- One short line per feature, in plain words
- Say what the reader gets, not which types exist
- Five to seven lines are enough

## Requirements

| Platform | Needs                                                                               |
| -------- | ----------------------------------------------------------------------------------- |
| .NET     | .NET 8 or newer, or a runtime that supports .NET Standard 2.1                       |
| Unity    | Unity 6.7 or newer and [NuGetForUnity](https://github.com/GlitchEnzo/NuGetForUnity) |
| Godot    | The .NET version of Godot 4                                                         |

## Installation

### .NET

```bash
dotnet add package {{Author(P)}}.{{Name(P)}}
```

### Unity

1. In Window > NuGet > Manage NuGet Packages, search for `{{Author(P)}}.{{Name(P)}}` and install it.

2. Add this line to `dependencies` in `Packages/manifest.json`:

    ```json
    "com.{{Author(L)}}.{{Name(L)}}": "https://github.com/{{Github}}/{{Name(P)}}.git?path=src/{{Author(P)}}.{{Name(P)}}.Unity/Packages/com.{{Author(L)}}.{{Name(L)}}"
    ```

3. Create a `csc.rsp` file in your `Assets/` directory with the following content to enable C# 10 features:

    ```text
    -langversion:10
    -nullable:enable
    ```

### Godot

1. Install the NuGet package:

    ```bash
    dotnet add package {{Author(P)}}.{{Name(P)}}
    ```

2. Download the addon from the [latest release](https://github.com/{{Github}}/{{Name(P)}}/releases/latest) and extract it to your project's `addons/` folder.

3. Enable the plugin in Project > Project Settings > Plugins.

## Quick Start

```csharp
using {{Author(P)}}.{{Name(P)}};

// The smallest example that does something useful
```

## Usage

### Unity

```csharp
using {{Author(P)}}.{{Name(P)}}.Unity;

// Your code here
```

### Godot

```csharp
using {{Author(P)}}.{{Name(P)}}.Godot;

// Your code here
```

## Agent Skills

The package ships an agent skill, `{{Author(L)}}-{{Name(L)}}`, with the rules for game code that uses it.

- **Unity:** the package's `Skills~` folder.
- **Godot:** the addon's `skills` folder.
- **.NET:** `skills/{{Author(L)}}-{{Name(L)}}/SKILL.md` in the NuGet package.

## Development

Building needs the .NET 10 SDK.

```bash
dotnet build                        # Build all projects
dotnet format                       # Format code
dotnet test                         # Run tests
dotnet pack -c Release              # Create NuGet packages
```

- `src/{{Author(P)}}.{{Name(P)}}/` - Core .NET library (`net10.0`, `net9.0`, `net8.0`, `netstandard2.1`)
- `src/{{Author(P)}}.{{Name(P)}}.Unity/` - Unity package
- `src/{{Author(P)}}.{{Name(P)}}.Godot/` - Godot addon
- `tests/` - xUnit tests
- `sandbox/` - Sample applications for testing

## Contributing

<!--#if (github == "grovegs") -->
Contributions are welcome. Please read the [contribution guide](https://github.com/grovegs/.github/blob/main/CONTRIBUTING.md) first.
<!--#else -->
Contributions are welcome! Please feel free to submit a Pull Request.
<!--#endif -->

## License

<!--#if (github == "grovegs") -->
Copyright © Grove Games. {{Author(P)}}.{{Name(P)}} is open source under the [MIT license](LICENSE).

[![Grove Games](https://raw.githubusercontent.com/grovegs/.github/main/images/grove-games.svg)](https://grove.gs)
<!--#else -->
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
<!--#endif -->

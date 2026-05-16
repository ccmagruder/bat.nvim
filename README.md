# bat.nvim

**B**uild **a**nd **T**est - Run shell commands in a dedicated terminal window. Commands are defined in a JSON config file.

## Installation

### NixVim

```nix
{ pkgs, ... }:
{
  programs.nixvim = {
    extraPlugins = [
      (pkgs.vimUtils.buildVimPlugin {
        name = "bat.nvim";
        src = pkgs.fetchFromGitHub {
          owner = "ccmagruder";
          repo = "bat.nvim";
          rev = "main";
          hash = ""; # nix will tell you the correct hash
        };
      })
    ];

    extraConfigLua = ''
      require("bat").setup({ enabled = true })
    '';

    keymaps = [
      {
        mode = "n";
        key = "<leader>b";
        action = "<cmd>Bat build<cr>";
        options.desc = "Run build";
      }
      {
        mode = "n";
        key = "<leader>t";
        action = "<cmd>Bat test<cr>";
        options.desc = "Run test";
      }
    ];
  };
}
```

### lazy.nvim

```lua
{
  "ccmagruder/bat.nvim",
  opts = {
    enabled = true,
    path = "$PWD/.bat.json",
  },
}
```

## Configuration

Create a `.bat.json` file in your project root:

```json
{
  "configure": "cmake -B build -DCMAKE_BUILD_TYPE=Debug",
  "build": "cmake --build build",
  "test": "ctest --test-dir build --output-on-failure",
  "clean": "cmake --build build --target clean"
}
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | boolean | `true` | Enable the plugin |
| `path` | string | `"$PWD/.bat.json"` | Path to JSON config file |

## Usage

```vim
:Bat configure   " Runs the 'configure' command from .bat.json
:Bat build       " Runs the 'build' command
:Bat test        " Runs the 'test' command
:Bat clean       " Runs the 'clean' command
```

The command opens a vertical split terminal window. Running another command reuses the same window and replaces the previous terminal buffer.

## Development

### Running Tests

Enter the dev shell and run the test suite:

```bash
nix develop
nvim --headless -u tests/minimal_init.lua -c 'PlenaryBustedDirectory tests/'
```

The dev shell sets `BAT_PATH` to the repo root and `PLENARY_PATH` to the nixpkgs plenary.nvim, which are required by the test runner.

## License

MIT

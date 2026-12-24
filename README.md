<div align="center">
  <img src="https://github.com/sxyazi/yazi/blob/main/assets/logo.png?raw=true" alt="Yazi logo" width="20%">
</div>

<h3 align="center">
 Nord Flavor for <a href="https://github.com/sxyazi/yazi">Yazi</a>
</h3>

## 👀 Preview

<img src="preview.png" width="600" />

## 🎨 Installation

#### For latest yazi version

```sh
ya pkg add AdithyanA2005/nord
```

#### For yazi version <= 25.5.28

```sh
ya pack -a AdithyanA2005/nord
```

## ⚙️ Usage

To use Nord in both dark and light modes, change the content of your `theme.toml` to:

```toml
[flavor]
dark = "nord"
light = "nord"
```

If you only want Nord in dark mode, omit the `light` line. On recent Yazi versions, themes are switched automatically based on the terminal's dark/light mode, so setting both ensures the flavor always activates.

Make sure your `theme.toml` doesn't contain anything other than `[flavor]`, unless you want to override certain styles of this flavor.

See the [Yazi flavor documentation](https://yazi-rs.github.io/docs/flavors/overview) for more details.

## 📜 License

The flavor is MIT-licensed, and the included tmTheme is also MIT-licensed.

Check the [LICENSE](LICENSE) and [LICENSE-tmtheme](LICENSE-tmtheme) file for more details.

# GW2 AddonCommon

Code that the Nexus addons [GW2 HelperBox++](https://github.com/franneck94/GW2HelperBox) and [GW2 TraderBox](https://github.com/franneck94/GW2_TraderBox) share. It is no addon itself, both have it as the submodule `common`.

| Part | What it is for |
| --- | --- |
| `httpclient` | Requests in the background |
| `nlohmann` | JSON library |
| `src/Theme` | Themes, buttons, cards, and coins |
| `src/Popup`, `src/Icons`, `src/Wiki` | Popups, icons of items, and links to the wiki |
| `src/ItemPrices` | Prices of the trading post |
| `src/Professions`, `src/KeyboardCapture`, `src/Shared` | Professions, keys, and the global state |
| `scripts` | Images to C arrays, and the database for clangd |

## Use it in an addon

- Provide the target `third_party_libs`, see `CMakeLists.txt`, and call `add_subdirectory(common)`. Then link `addon_common`.
- Define `Globals::ADDON_NAME` and `Globals::KB_TOGGLE_WINDOW`.

## Change it

Commit and push the change here first, then update the submodule in both addons:

```
git submodule update --remote common
```

Code that only one addon needs does not belong here.

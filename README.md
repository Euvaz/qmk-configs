# QMK Configs

These are the [QMK](https://qmk.fm/) keymaps for my ErgoDox EZ keyboard and Ploopy trackball.
The repository is an [external userspace](https://docs.qmk.fm/newbs_external_userspace), so it holds only my files and needs no fork of the QMK firmware.

## Devices

| Device                   | QMK target                    | Keymap                                                  |
| ------------------------ | ----------------------------- | ------------------------------------------------------- |
| ErgoDox EZ               | `ergodox_ez/base`             | [`virgil`](keyboards/ergodox_ez/keymaps/virgil)         |
| Ploopy Classic Trackball | `ploopyco/trackball/rev1_007` | [`virgil`](keyboards/ploopyco/trackball/keymaps/virgil) |

Each target matches one hardware revision, so check yours before flashing.

### ErgoDox EZ

| Layer  | Purpose                                | Activation                                      |
| ------ | -------------------------------------- | ----------------------------------------------- |
| `BASE` | QWERTY                                 | Default                                         |
| `SYMB` | Symbols, function keys, and number pad | Hold the bottom-right key, or tap it five times |
| `MDIA` | Mouse and media keys                   | Hold `;`                                        |

- **Dual-role keys:** Escape acts as Control when held, and the grave accent acts as Alt.
- **Faster holds:** Pressing another key while a dual-role key is down selects its hold action immediately.
- **No tap repeat:** `QUICK_TAP_TERM` is `0`, so a quick tap and hold selects the hold action instead of repeating the key.

### Ploopy Classic Trackball

The five buttons are left, middle, right, back, and forward.
The pointer starts at 600 DPI, the lowest built-in setting.

## Setup

Install the QMK CLI by following the [official instructions](https://docs.qmk.fm/newbs_getting_started), and then download the firmware:

```shell
qmk setup
```

Clone this repository, and then point QMK to it from inside the clone:

```shell
git clone https://github.com/Euvaz/qmk-configs.git
cd qmk-configs
qmk config user.overlay_dir="$(realpath .)"
```

These keymaps were last built with QMK commit [`1e340cd`](https://github.com/qmk/qmk_firmware/commit/1e340cd59c).
If a newer version fails to build, check out that commit in the firmware folder and run `qmk git-submodule`.

## Usage

Build the firmware for both devices:

```shell
qmk userspace-compile
```

Build and flash one device:

```shell
qmk flash -kb ergodox_ez/base -km virgil
qmk flash -kb ploopyco/trackball/rev1_007 -km virgil
```

QMK waits for the device to enter its bootloader before it writes the firmware.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
The keymaps are based on the QMK defaults, and the upstream copyright notices remain in place.

# t2fanrd-arch

Arch Linux `PKGBUILD` and prebuilt packages for **t2fanrd** — a fan control daemon written in Rust for Macs with the Apple T2 Security Chip.

## Why this repository?

The legacy C-based `t2fand` daemon is no longer compatible with modern `applesmc` kernel patches. This package builds the Rust rewrite by [sharpenedblade](https://github.com/sharpenedblade/t2fanrd) with automated CI builds for Arch Linux.

## Installation

### Option 1: Prebuilt Package (Recommended)

Download the latest `.pkg.tar.zst` package from the [Releases](../../releases) page and install it:

```bash
sudo pacman -U t2fanrd-git-*.pkg.tar.zst
```

### Option 2: Build from Source

```bash
git clone https://github.com/UncleZI/t2fanrd-arch
cd t2fanrd-arch
makepkg -si
```

## Usage

Enable and start the systemd service:

```bash
sudo systemctl enable --now t2fanrd.service
```

## Configuration

On first launch, `t2fanrd` generates a default configuration file at `/etc/t2fand.conf` (or `/etc/t2fanrd.conf` depending on upstream version). You can customize fan curves (`linear`, `exponential`, `logarithmic`) and temperature thresholds (`low_temp`, `high_temp`) per fan.

![Fan Curve](Fan%20Curve.png)

## Credits
- [sharpenedblade/t2fanrd](https://github.com/sharpenedblade/T2FanRD) for maintaining the active Rust fork compatible with modern `macsmc_hwmon`.
- [GnomedDev/T2FanRD](https://github.com/GnomedDev/T2FanRD) for the original Rust rewrite of the T2 fan daemon (now archived).
- [NoaHimesaka1873/t2fand](https://github.com/NoaHimesaka1873/t2fand) for the original PKGBUILD structure.

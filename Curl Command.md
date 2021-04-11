# cURL Command

Bds Manager Core will need cURL for small requests for version files faster for many other things within Bds Maneger Core.

If not installed, Bds Maneger Core will fail when trying to install or update the Packages.

## Windows 10

If you are on Windows 10 and have vcpkg installed just install: `vcpkg install curl [tool]`. More information in the [vcpkg](https://github.com/Microsoft/vcpkg) Repository

## Windows 7, 8, 8.1

Download some of the files from the [cURL](https://curl.se/dlwiz/?type=bin&os=Win64&flav=-) website and add to `C:\Windows\System32` or `C:\Windows`

## Linux

- Ubuntu/Debian: `sudo apt install -y curl`

- RHEL/CentOS/Fedora: `sudo yum install curl`

- ArchLinux: `pacman -Sy curl && pacman -Qi curl`

## MacOS

cURL is already pre-installed on MacOS, if it is not, just install it with Xcode.

# Kat : An Operating System made from Scratch

> [!WARNING]
> Kat is still a work in progress. A lot of things are missing or broken, so don't expect it to be perfect.

## About
Kat is a small OS for x86_64 PCs, written in C++, C and assembly.

## Build and run
You need Linux or WSL.

```sh
sudo apt install clang lld nasm make git xorriso mtools dosfstools fdisk python3 qemu-system-x86
make run
```

`make iso` builds `build/kat.iso`, you can flash it to a USB stick with Rufus (DD mode).

## Roadmap

- [x] Boot screen
- [ ] Keyboard and mouse
- [ ] Disks and files
- [ ] Desktop

## Contributing

Kat is a personal project, but contributions are welcome!

- Found a bug? Open an [issue](https://github.com/nakymdev/Kat-OS/issues) and explain how to reproduce it.
- Want to fix something or add a feature? Fork the repo, make your changes and open a pull request.
- Not sure about an idea? Open an issue first so we can talk about it.

Please test your changes in QEMU (`make run` and `make run-uefi`) before sending a pull request.

## Credits

- [Limine](https://github.com/limine-bootloader/limine) (bootloader)

# KernelForge

**Write your kernel in C. Build a bootable ISO. All from your browser.**

KernelForge is a browser-based kernel development environment that lets you write C code, compile it into a 32-bit x86 Multiboot ELF kernel, and package it into a bootable ISO image — without needing a local C compiler.

## Features

- **C Code Editor** — CodeMirror editor with syntax highlighting and line numbers.
- **Built-in C Compiler** — A custom JavaScript compiler that translates a supported subset of C into 32-bit x86 machine code.
- **ISO Builder** — Generates ISO 9660 images with El Torito boot support.
- **Limine Bootloader** — Uses Limine to boot your kernel.
- **Custom Kernel Support** — Upload your own `kernel.elf` instead of compiling editor code.
- **Error Highlighting** — Compiler errors can highlight the corresponding line in the editor.
- **Browser-Based** — The compilation and ISO generation workflow runs directly in your browser.

## Getting Started

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Edit the starter C kernel or write your own.
4. Press **Build ISO** or use `Ctrl + Enter`.
5. Download the generated `myos.iso`.
6. Boot the ISO in QEMU, VirtualBox, or VMware using BIOS mode.

You can also upload an existing `kernel.elf` using the provided upload option.

## Example Kernel

KernelForge includes a starter kernel:

```c
static void print(const char *s, int row) {
    volatile unsigned short *vga =
        (volatile unsigned short *)0xB8000;

    for (int i = 0; s[i]; i++)
        vga[row * 80 + i] =
            (unsigned short)(0x0F00 | (unsigned char)s[i]);
}

void kmain(void) {
    print("Hello from my own kernel!", 0);

    for (;;)
        __asm__ volatile ("hlt");
}
```

The compiler provides a Multiboot header and stack, then calls `kmain()`.

## Compiler Support

KernelForge implements a subset of C, including:

- Integer types, pointers, arrays, and structures
- Unions, enums, and typedefs
- Function pointers
- C operators
- `if`, `while`, `do`, `for`, `switch`, and `goto`
- Global and local initializers
- String literals
- Basic preprocessing, including `#define`, `#ifdef`, and `#if`

### Current Limitations

The compiler does not support all of standard C.

Currently unsupported features include:

- Floating-point numbers
- 64-bit integers
- Bit-fields
- Structures passed by value in function calls
- Variadic functions

KernelForge currently targets **32-bit x86** kernels.

## Bootloader

KernelForge uses [Limine](https://github.com/limine-bootloader/limine) as its bootloader.

The Limine BIOS boot files are embedded into the page. You can also supply the files manually using the optional Limine file picker.

Limine is licensed under the BSD 2-Clause License. See the Limine repository for its license and copyright notice.

## Testing

Generated ISO images can be tested with:

- QEMU
- VirtualBox
- VMware

The built-in boot configuration currently targets BIOS mode.

## Project Status

KernelForge has successfully generated an ISO that boots in QEMU and runs a custom C kernel.

**Proof of concept:**

`Hello from my own kernel!`

## License

Add your chosen project license here.

Note: KernelForge includes third-party components and embedded Limine bootloader files. Their respective licenses and notices must be preserved.

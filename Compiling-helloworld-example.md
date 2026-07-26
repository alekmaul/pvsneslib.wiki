If you have installed successfully PVSneslib, you also have snes-examples installed.  
Go to `snes-examples/hello_world` to have the famous Hello World example.  

# Tips to help you with coding

In this example, all the source code are in the **src** directory. It consists of only one file **hello_world.c**.  
You can change this behavior by adding a SRC variable in the **makefile**.  

It works if you set the SRC variable before the include of snes_rules :
```makefile
SRC=./source

include ${PVSNESLIB_HOME}/devkitsnes/snes_rules`
```

If you are skilled with assembly code, you can also add another variable to allow the creation of **.dbg** files, each debug file is create during compilation process.

```makefile
export PVSNESLIB_DEBUG=1

include ${PVSNESLIB_HOME}/devkitsnes/snes_rules`
``` 

`hello_world` example uses a specific compilation rule to avoid to have all the logs of how the compilation process works.
```makefile
all: buildWithSummary

buildActual: $(OBJS) $(ROMNAME).sfc
```

`buildWithSummary` and `buildActual` are mandatory to use this specific compilation rule and defined in **snes_rules**.

>[!NOTE]
>All the logs are saved in the file named `hello_world.log`.

If you want all the logs, replace these two entries with:
```makefile
all: $(ROMNAME).sfc
```

# Note on hdr.asm

>[!IMPORTANT]
>Since **v4.6** of PVSnesLib, hdr.asm is generated automatically by snes_rules from a few variables you set in your Makefile (ROMNAME, ROMTITLE, ROMSIZE, SRAMSIZE, COUNTRY, …).

You no longer need to hand-edit it. If you want full manual control over the header instead, set **AUTOHDR := 0** in your Makefile and use your own hdr.asm.

See SNES ROM Header [wiki page](https://github.com/alekmaul/pvsneslib/wiki/SNES-ROM-Header) for the full list of variables.

You need to add the variables for the header configuration of the SNES rom in the **makefile**.
```makefile
# ROMNAME and variables are  used in snes_rules file
export ROMNAME := hello_world
export ROMTITLE := LIBSNES HELLO WORLD
``` 

# Explanation of main code

As any C program, the main function is mandatory and is the entry point automatically called on boot.

Here is the complete code of **Hello World** example:

```c
#include <snes.h>

//---------------------------------------------------------------------------------
int main(void)
{
    // Initialize text console with our font
    // Default Map is 0x6800, Gfx is 0x3000 and offset is 0
    consoleInitDefaultText(0);

    // Init background
    bgSetGfxPtr(0, 0x3000);
    bgSetMapPtr(0, 0x6800, SC_32x32);

    // Now Put in 16 color mode and disable Bgs except current
    setMode(BG_MODE1, 0);
    bgSetDisable(1);
    bgSetDisable(2);

    // Draw a wonderful text :P
    consoleDrawText(10, 10, "Hello World !");
    consoleDrawText(6, 14, "WELCOME TO PVSNESLIB");
    consoleDrawText(3, 18, "HTTPS://WWW.PORTABLEDEV.COM");

    // Wait for nothing :P
    setScreenOn();

    while (1)
    {
        WaitForVBlank();
    }
    return 0;
}
```

The SNES initialization is now handled automatically by the runtime system, so you can start directly with your program logic. If you need console text functionality, you can initialize the text console with:

```c
    // Initialize text console with our font
    // Default Map is 0x6800, Gfx is 0x3000 and offset is 0
    consoleInitDefaultText(0);
```

It will use the default font shipped with PVSnesLib.  

<img width="512" height="48" alt="hello_world_tut00" src="https://github.com/user-attachments/assets/fa4faae6-49c5-4cb3-b517-e3a045c9ee66" />

After that, we must declare where the SNES need to put the background in VRAM and we put the SNES in mode 1, which is the most popular mode for games:

```c
    // Init background
    bgSetGfxPtr(0, 0x3000);
    bgSetMapPtr(0, 0x6800, SC_32x32);

    // Now Put in 16 color mode and disable Bgs except current
    setMode(BG_MODE1, 0);
    bgSetDisable(1);
    bgSetDisable(2);
```

That's all, just after, we put the text and wait for an inifite loop!
    
```c
    // Draw a wonderful text :P
    consoleDrawText(10, 10, "Hello World !");
    consoleDrawText(6, 14, "WELCOME TO PVSNESLIB");
    consoleDrawText(3, 18, "HTTPS://WWW.PORTABLEDEV.COM");

    // Wait for nothing :P
    setScreenOn();

    while (1)
    {
        WaitForVBlank();
    }
    return 0;
```

# How to compile

In a command line window, in **hello_world** directory, just type:

```bash
make clean
```

and then

```bash
make 
```
It will produce small set of lines to explain what's going on (it's also here where you can see errors).

<img width="718" height="320" alt="hello_world_tut02" src="https://github.com/user-attachments/assets/1545ce62-c62b-4ded-845a-ff42a07c84e6" />

>[!NOTE]
>The full set of logs are saved in the file named `hello_world.log`.

you will have a **.sfc** file produced name **hello_world.sfc**.

When you run it in mesenCE, you will see this screen:

<img width="261" height="285" alt="hello_world_tut01" src="https://github.com/user-attachments/assets/01b85651-a390-4693-99c3-76f4e7220955" />

That's all! you're ready to do a great SNES game for our awesome console. Try to look at all examples to understand how to use joypad, other graphic modes, and so on.

Next step is to understand how to handle background and graphics, I suggest to consult the Background [wiki page](https://github.com/alekmaul/pvsneslib/wiki/Backgrounds) for that.

# SteamOS (using Bottles)

Open `Discover`, search for `Bottles`, install and launch it.

![](/rsrc/bottles_0.png)

After launching it and finishing setting up go to Bottles section.

![](/rsrc/bottles_1.png)

Create new bottle. Name it however you want. In our case I will name it `AssetEditor`.

![](/rsrc/bottles_2.png)

Change from `Application` to `Custom`, change runtime from `soda` to `sys-wine`. Both work, but the `soda` one has flickering. Also change architecture to 32-bit. Hit `Create` and wait.

![](/rsrc/bottles_3.png)

After it finishes creating, go to `Dependencies`.

![](/rsrc/bottles_6.png)

In `Dependencies`, find and install both `allfonts` and `dotnetdesktop8`.

![](/rsrc/bottles_7.png)

![](/rsrc/bottles_8.png)

After you finish installing those, go back and hit `Add Shortcuts...`. Add Asset Editor executable. Note that it has to be the x86 one.

![](/rsrc/bottles_9.png)

After you've added it as a shortcut just press `Launch`.

![](/rsrc/bottles_10.png)

Asset Editor should now be ready to use!

![](/rsrc/bottles_11.png)

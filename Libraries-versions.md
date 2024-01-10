Those are the versions of my downloaded libraries, if you're struggling to get it to compile, you should try them out, as it's confirmed that they're functional for Miu Engine, in alphabetical order:

# (REQUIRED) Install [Haxe 4.3.2 (Recommended)](https://haxe.org/download/version/4.3.2/) because old version for Haxe is breaking the game and the entire source code with library stuff

## METHOD 1

Next, now you need to install on Command Prompt\Windows PowerShell this stuff:

`haxelib install lime`
\n`haxelib install openfl`
\n`haxelib install flixel`
\n`haxelib install flixel-addons`
\n`haxelib install flixel-ui`
\n`haxelib install flixel-tools`
\n`haxelib install SScript`
\n`haxelib install hxCodec`
\n`haxelib install tjson`
\n`haxelib git flxanimate https://github.com/ShadowMario/flxanimate dev`
\n`haxelib git linc_luajit https://github.com/superpowers04/linc_luajit`
\n`haxelib git hxdiscord_rpc https://github.com/MAJigsaw77/hxdiscord_rpc`

### After when you install everything, you need to install [Visual Studio 2019 Community (It's not recommended because have VS 2022, but it is required (this link is go to download directly))](https://download.visualstudio.microsoft.com/download/pr/3105fcfe-e771-41d6-9a1c-fc971e7d03a7/8eb13958dc429a6e6f7e0d6704d43a55f18d02a253608351b6bf6723ffdaf24e/vs_Community.exe) and you need to install MSVC because it's requred for hxcpp. Haxe is using C++ for compiling

## AND go to "Miu Engine Source Code" and run command `haxelib run lime build windows` or `haxelib run lime test windows` in Command Prompt\Windows PowerShell for compile or test

## METHOD 2 (USING BAT FILE)

# (REQUIRED) Install [Haxe 4.3.2 (Recommended)](https://haxe.org/download/version/4.3.2/) like METHOD 1

Go to "Miu Engine Source Code"\setup and run setup-msvc-win.bat (to install Visual Studio 2019 Community automatic) and run setup-windows.bat (to install all libraries)

### AND go to "Miu Engine Source Code"\art and run "build_x64.bat" or "test_x64-debug.bat" for compile or test in debug
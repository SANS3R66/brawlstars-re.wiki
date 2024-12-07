> I'll be using [MT Manager 2](https://mt2.cn/download/). (first hyperlink on the website). But you can use any other tool that can parse .dex files.

## Injecting Frida Gadget

The first thing is the APK file itself. Download it from somewhere, for example, from https://www.apkmirror.com/.

Secondly, you need to download Frida Gadget itself.
You can download it from https://github.com/frida/frida/releases.

We should be interested in 
frida-gadget-x.x.x.x-android-arm.so.xz and frida-gadget-x.x.x.x-android-arm64.so.xz. Since they are archives, unzip them first.

Now, in MT Manager 2, open your APK file. Then open classes.dex, and select Dex+. Now use Search to find the line loadlibrary. Click on the most recent result found. You'll get something like:

> smali
```cpp
const-string v0, "g"

.line 5921
invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V
```

That's great. Now, literally copy this code and paste it in after that. But in general, it is better to read about [gadget](https://frida.re/docs/gadget/) in general first.

Replace the "g" with the name of your library (without lib and .so). You should get something like this:

> smali
```cpp
const-string v0, "cat"

.line 5921
invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V
```

Awesome! Now frida gadget will load after libg.so.

Now, save your changes and compile. After the end of everything you have done (not now), don't forget to sign the APK file.

Forgot to say here. Your library should be in one of the libs/ folders, depending on the APK architecture and frida gadget. You can name it whatever you want, but the main thing is that it should have this format: `lib*.so`.

Now we need to set it up. Next to our library we need to create a file `lib*.config.so`. The name of the config file must match the name of the library.

Type this in the config:
```json
{
  "interaction": {
    "type": "listen",
    "address": "127.0.0.1",
    "port": 27042,
    "on_port_conflict": "fail",
    "on_load": "wait"
  }
}
```

(the best for debugging) so you can connect to Brawl Stars as you could through Frida Server using frida-tools:

```bash
$ frida -U -f re.frida.Gadget -l index.js
```

Or you can write it in:

```json
{
  "interaction": {
    "type": "script",
    "path": "somescript.js"
  }
}
```

and Frida will automatically run the script specified in the path. The file name and extension can be any, but the script itself must follow JavaScript or JavaScript bytecode.

## Making a simple script

Follow [frida JavaScript API](https://frida.re/docs/javascript-api/).
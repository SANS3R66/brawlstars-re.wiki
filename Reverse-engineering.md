## Starting reverse engineering.

To start reverse engineering, you need a disassembler tool.

The most common one in the SCRE community is the IDA Pro.

It is paid, and at a very high price, but provides a lot of functionality.

> Where to get it from is up to you. I won't provide a link to IDA Pro for obvious reasons.

You can also try Binary Ninja. It is not very different from IDA Pro, but as I know the decompilation is a bit better than IDA Pro.

> In addition to the average price, a bonus is the VERY high RAM usage.

## I got the disassembler tool. What should I do next?

### Further, I'm assuming that you're already familiar with (at least) the basics of programming languages and how they are organized.
### By the way, I'm not an expert, you could even say I'm a beginner.

Let's get started. The library itself is called libg.so.

You can take any libg.so and open it through IDA Pro... and see that you will find literally nothing useful there!

It is better to let IDA Pro analyze to the end first. You can see when it has finished by looking at the yellow circle. If the circle is green, the analysis is complete.

But still, how to find at least some functions? Well, in reverse engineering, functions and other data are found through strings. In Brawl Stars, as in other games, strings are xor-encrypted.

> Therefore, it is pointless to analyze a raw library. We will come back to this later.

## Getting the strings.

It's actually relatively easy to get strings

You just need to dump the library itself; you can do this with various tools, but I'll use [PADumper](https://github.com/BryanGIG/PADumper). It's the easiest to use.

But it requires Root. You can use virtual machines or emulators if, for example, you have Root blocked and you can't get it (like me).
> Run Brawl Stars, open PADumper, select Brawl Stars, then write the name of the libg.so library.
Don't forget to check Fix ELF, as it (in my small experience) fixes the library well. But IDA Pro will still complain about a strangely compiled file.

And there it is! A library with strings. It can be a bit broken, but it allows you to analyze Brawl Stars.

## Analyzing

Remember what I said about “it's pointless to analyze a raw library”? Well, that's not entirely true. In fact, there is a single case where the library has DWARF Info (debug symbols). Brawl Stars v36.218.

So what do these “debug symbols” provide? Function names. This is the most important thing, which gives more information about what is going on around. But they are a bit broken, and the names are very gaunt. You can use this script (thanks Primo) in IDA Pro (using IDC, Run Command tab)

```cpp
//      This script fixes v36 bs lib's glitched debug symbols.
//

#include <idc.idc>

static main() {
  auto ea,x;

  for ( ea=get_next_func(0); ea != BADADDR; ea=get_next_func(ea) ) {
    x = get_func_flags(ea);
    auto func_name = GetFunctionName(ea);
    auto new_name = "_" + func_name;
    MakeName(ea, new_name);
    
    
  }
  msg("All functions got patched with success!");
}
```

and your names will turn from 

![before](https://github.com/user-attachments/assets/e929247b-c803-42cd-8c9a-dfc4434374f9)

to

![after](https://github.com/user-attachments/assets/92986348-44d8-4ccd-a077-5aaf5479530b)


Unfortunately, this version still has xor encryption, so you'll have to dump it. Well, or you won't have to dump it, because [here's a link](https://mega.nz/file/e3AB3YqQ#Z1y4M-9rlUvA274IZgvKuqeq2k17Zj5EHu5SxqZMQXY) to a non-dumped libg.so and a dumped one. They're all version 36.218.
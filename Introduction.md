<a name="introduction"></a>
# Introduction

In this section you will learn how to download and configure development environment required for modding, compile your first mod, and see it in game.

The guide will focus on creating a mod that modifies the game logic, i.e. not just a world generation template. World generation will be covered in another section.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Modding Ethics](#modding-ethics)
- [Downloads](#downloads)
  * [Visual Studio Community 2019](#visual-studio-community-2019)
  * [dotPeek](#dotpeek)
  * [Notepad++](#notepad)
  * [AssetStudio (optional)](#assetstudio-optional)
- [Visual Studio installation](#visual-studio-installation)
- [Decompiling the game files](#decompiling-the-game-files)
- [Your first mod](#your-first-mod)

<a name="introduction-prerequisites"></a>
## Prerequisites
* Windows OS - .NET Framework 3.5 used by the game is not supported on other operation systems. Workarounds exist but will not be covered in this guide and there are not many people modding on other systems to get help from.
* At least basic knowledge of C# (you *will* be required to read up on more advanced concepts, depending on the depth of your mod). **We will not teach you C#, that one is on you.**
* Understanding of [Harmony](https://github.com/pardeike/Harmony) - the library we use for patching game methods. **Reading and understanding [Harmony documentation](https://harmony.pardeike.net/articles/patching.html) is absolutely mandatory before proceeding.**

  
<a name="introduction-modding-ethics"></a>
## Modding Ethics
First and foremost, **don't be a jerk.** We're a small and tight knit community with most modders knowing one another.  

**Keep in mind that you are dealing with Intellectual Property that does not belong to you.**  
You have **absolutely no rights** to distrubution of the game code, assets or any files that come from Klei.  Do not upload the decompiled sources to any repository, it is illegal. For more content creation guidelines, please [read these policies by Klei](https://www.klei.com/mod-player-creation-policy).

**Respect others and their work. Code being publicly available does not mean you are permitted to copy it and use as your own.**  
All modders work hard on their mods and nobody likes when their stuff is used without their permission. Many display their code publicly so that others can learn from it, but will get upset if you blatantly copy big chunks of their work. Always check the license in the repository or whether the author wrote something about permissions in the repository readme file - licenses like MIT allow free use of the code, but if there is no license in the repository it means you are not licensed to use it at all, unless given explicit permission from the author.

**When in doubt - ask, but put in effort first.**  
We reside in a [discord server](https://discord.gg/EBncbX2) (in the modding section) where we are happy to help you get started, but don't try to skip on reading the guide and rush to about things covered here. ~~There are no *dumb questions*~~ (okay, there are), but most of them can be solved through a simple search.
  
<a name="introduction-downloads"></a>
## Downloads

Below you will find links to the required tools. All tools not marked as optional are mandatory. Everything linked below is free to use. 

*If you know what you're doing you're welcome to use different tools, but these tools are something we can help with.*

<a name="introduction-downloads-visual-studio-community-2019"></a>
### Visual Studio Community 2019
***Download link:*** https://visualstudio.microsoft.com/vs/  
This will be your primary tool for editing C# and browsing game code.  
*Installation instructions will be presented in the next chapter of this guide.*

<a name="introduction-downloads-dotpeek"></a>
### dotPeek
***Download link:*** https://www.jetbrains.com/decompiler/download/#section=web-installer  
Used to decompile game libraries to be able to read the source code.

*Alternatives:* [dnSpy](https://github.com/0xd4d/dnSpy/releases)

<a name="introduction-downloads-notepad"></a>
### Notepad++
***Download link:*** https://notepad-plus-plus.org/downloads/  
Or any other sensible text editor. Just don't use Windows Notepad. Please. We'll hate you.

<a name="introduction-downloads-assetstudio-optional"></a>
### AssetStudio (optional)
***Download link:*** https://github.com/Perfare/AssetStudio/releases  
A small tool for extracting Unity assets - you can extract animation files from the game. Optional tool, install only if you want to dig into unused assets, or you can always download it later.
  
<a name="introduction-visual-studio-installation"></a>
## Visual Studio installation

Visual Studio is *huuuuuuuge*, but don't fret - you need only a few things.

* In the **Workloads** tab, select *.NET desktop environment*

    ![image](./img/intro-visualstudio-install-1.png)

* In the **Individual components** tab, select *.NET Framework 3.5 development tools*.
  
    ![image](../img/intro-visualstudio-install-2.png)

After it installs, you're good to go.  
  
*Note:* if you are a student with a *.edu* email, you may be eligible for a free student license of [Reshaper](https://www.jetbrains.com/resharper/). It's a Visual Studio extension that makes life a bit nicer. Without a student license it's rather expensive, so don't feel pressured to get it.
  
<a name="introduction-decompiling-the-game-files"></a>
## Decompiling the game files

To be able to make modifications to the code, you need to decompile it first. It's a process of that will allow you to turn the compiled game assemblies into readable code on which you will base your patches.

The program we use for decompilation is called **dotPeek**. 
  
<a name="introduction-your-first-mod"></a>
## Your first mod
  

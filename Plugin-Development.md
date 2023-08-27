Being able to create a basic character is nice and all, but what if you have an especially unique idea that can't be made using the existing config options? In this case, you'd want to write a plugin to manage all of your character's unique attributes. This page outlines the general process of creating a ***Chaos Fortress*** character plugin, as well as general guidelines to ensure your plugin works seamlessly with ***Chaos Fortress***.

****NOTICE: This page does *NOT* teach you how SourceMod plugins are written. It only explains what you need to do to make your ability plugin work with **Chaos Fortress***. As such, this page is only for those who already know how to develop SourceMod plugins.***

# *The Basics*
First, you'll want to make sure you `#include <cf_include>.` This will give you access to all of [***Chaos Fortress***' forwards and natives](https://github.com/SupremeSpookmaster/Chaos-Fortress/wiki/Developer-Forwards-and-Natives).
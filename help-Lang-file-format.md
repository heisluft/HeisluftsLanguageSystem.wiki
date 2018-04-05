# .lang File Format:
Heislufts language System uses a slightly improved version of the "Minecraft style" .lang files. However, there are a few differences:
- Variables are declared with %1, %2 %... instead of %s, %s, etc. This has the following reason: Consider a Language file needing a variable twice. In Minecraft, you would do:
```text
unlocalized.string=Localized with 1: %s, 2: %s and 1: %s
```
```java
public void send(Player p) {
  sendingMethod("unlocalized.string", arg1, arg2, arg1);
}
```
HLS, however, allows you to do just:
```text
unlocalized.string=Localized with 1: %1, 2: %2 and 1: %1
```
```java
public void send(Player p) {
  sendingMethod("unlocalized.string", arg1, arg2);
}
```
This comes in handy especially if you have many double arguments.
- Second, HLS supports not only Line comments (#This will not be parsed), but also End-of-line Comments (This will be parsed #This not). This feature is used to allow you the commenting of your vars. Consider the following Example:
```text
unlocalized.string=%1 is %2 with a chance of %3 being more %4 than %1.
```
This is very hard to read, especially for people not knowing about the parsed arguments (e.g. translators). So you can comment your vars like this:
```text
unlocalized.string=%1 is %2 with a chance of %3 being more %4 than %1. # %1: first player name, %2: an adjective, %3 another player name, %4: another adjective 
```
Looks better, right?
- Last but not least, HLS uses bukkit style formatting instead of mojang formatting (&a instead of §a, etc.)
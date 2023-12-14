The main purpose of the Translations Framework is to provide a simple way for handling locale files.
At the sime time, it allows the separation of style and localization, which are two very different things.

The Framework does not enforce this separation, but as a server administrator I have thought about this a lot and want to introduce a style guide that helps to achieve that goal.

## Existing Styles
There is a collection of styles that is guaranteed to exist. I really want to encourage you to use these styles and let the server owner decide about the actual look.
Let me explain this in more detail with the following example:
```properties
update_available="<gray>[<blue>MyPlugin</blue>]</gray> <green>New update available at:</green> <click:...><hover:...><blue><ul>https://www.spigotmc.org/resources/translations-framework.113792/</ul></blue></hover></click>"
```
The translation string is fully valid. But it is a combination of style and translation and when you would ever like to fix the look and feel of your plugin, you were required to do it in every translation file separately.

Now lets look at the very same example but with the use of general styles.
```properties
prefix="<prefix>MyPlugin</prefix>"
update_available="<msg:prefix/><text>New update available at <url>https://www.spigotmc.org/resources/translations-framework.113792/</url></text>"
```
Now as you can see, we only declare actual text and not how its supposed to be styled.
The style comes from the style files, which might look like so:
```properties
prefix="<gray>[<c_primary>{slot}</c_primary>]</gray> "
text="<gray>"
url="<click:...><blue><ul>{slot}</ul></blue></click>"
```
Which can be easily changed for ALL messages from all plugins in all locales from one single line.
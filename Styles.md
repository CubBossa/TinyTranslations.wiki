Styles are a way of separating the look and feel of your plugin from the translation.

Each Translations instance owns a style dictionary, which is basically a set of new tags to use.
Example styles file:
```properties
negative="<red>"
positive="<green>"
list_element="<gray>- </gray><white>{slot}</white>\n"
cmd_syntax="<white><i><hover:show_text:Click to run><click:run_cmd:{slot}>{slot}</click></hover></i></white>"
```
The given styles storage provides three different styles that can be used within all messages of the Translations.
```properties
errors.no_perm="<negative>You don't have permission!</negative>"
# Here we create a list of commands without declaring at all what it will look like. We just claim that /creative is a command and a list element
# It will read the styles from the dictionary and give it the according look
cmd_help.list="<list_element><cmd_syntax>/creative</cmd_syntax></list_element><list_element><cmd_syntax>/survival</cmd_syntax></list_element>"
```

## Syntax

A style string can be created with two approachs.
Either, just open tags
```properties
a=<red>
b=<green><i>
c=<rainbow>
```
The parser will append the `{slot}` argument at the end and will parse it like every other style string:

The `{slot}` argument contains everything within the opening and the closing tag of your style.
So if we have style
```properties
a=<red>:)</red><green>{slot}</green><yellow>{slot}</yellow>
```
and message
```properties
b=<a>Hello world!</a>
```
it will take the style, replace the `{slot}` with the content between `<a>` and `</a>` ("Hello world!"), producing:
```properties
# The following result will be parsed by minimessage
result=<red>:)</red><green>Hello world!</green><yellow>Hello world!</yellow>
```

## Inheritance

Since Translations follow a tree structure, styles do inherit to child Translations.
Every style of the global Translations will be available for every other Translations, while plugin XY will only inherit its styles to its child Translations.
On name collisions, the child style will be preferred.


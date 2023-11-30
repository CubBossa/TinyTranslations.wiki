Welcome to the Translations Framework wiki!

The Translations Framework is a tool to handle localization for your Minecraft plugins.
It creates and parses language files into usable Components of the popular [Adventure Component API](https://docs.advntr.dev/index.html).
One core feature is a shared global language directory, that allows you to simply created shared translations for multiple plugins.

This looks like the following: at the start, there is just the global Translations instance.
Each application can either fork from the global instance or another translations instance. The result is a tree like structure of Translation instances, which will each use all language files and all styles from all direct and indirect predecessors in the tree.

```YML
/Server
  /plugins
    
    /lang
      global_styles.properties # <--- global styling rules
      en-US.yml # <--- global messages (like the server name)
    
    /YourPlugin
      /lang
        styles.properties # <--- application only styles
        en-US.yml # <--- application only messages
```

```properties
# A collection of styles that can be used in all successing Translations instances
text-light="<white>"
text="<gray>"
text-dark="<dark-gray>"
```
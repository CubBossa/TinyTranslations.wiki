Player languages are not set up by default. You must specify for each Translation instance how a players locale should be resolved. All sub Translations will inherit this behaviour.

The following example shows, how the client locale of a player is being used as plugin locale. This must not be, you could also easily use your servers player locale settings from your database or apply a random locale and so on.
```Java
class ExamplePlugin extends JavaPlugin {

    Translations translations;

    public void onEnable() {
        // ... nitialize Translations and all
        translations.setLocaleProvider(audience -> {
            Locale fallback;
            try {
                fallback = Locale.forLanguageTag(myConfig.fallbackLocale);
            } catch (Throwable t) {
                getLogger().log(Level.WARNING, "Could not parse locale tag '" + fileConfig.fallbackLocale + "'. Using 'en' instead.");
                fallback = Locale.ENGLISH;
            }

            if (audience == null) {
                return fallback;
            }
            if (!myConfig.usePlayerClientLocale) {
                return fallback;
            }
            return audience.getOrDefault(Identity.LOCALE, fallback);
        });
    }
    // ...
}
```

If a supplied locale is not included in the Messages dictionary, it will try to find the next best locale.
When a player chooses to play with locale `de-AU` and your plugin does not support the Austrian version of German, it will check if your plugin supports German ('de') next. Only if German is also not supported it will return 'en'.

This same pattern also applies to variants. Minecraft does not support variants, which is why you probably won't come across. 
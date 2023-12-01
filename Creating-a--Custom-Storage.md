A Translations instance can hold two types of storages: a MessageStorage and a StyleStorage. The storages define where to load locales and styles from and where to store them.
By default, YML and properties files are supported. It is possible though to implement SQL properties or CrowdIn support. Maybe this comes with future updates :)

## Message Storage

To provide a custom MessageStorage, first, implement the following interface.

```Java
public interface MessageStorage {
    /**
     * Reads and returns a whole message storage.
     * The operation does not affect the dictionary of any message instance.
     *
     * @param locale The locale to load all translations for.
     * @return a map of all values that were present in this storage. The map key is a {@link Message} instance that
     * is not yet part of any translations instance and must be assigned to be translatable.
     */
    Map<Message, String> readMessages(Locale locale);

    /**
     * Writes a collection of {@link Message} instances into the storage. If the storage already contains
     * a translation for a namespaced key, the value will not be affected.
     * The value to write will be provided by the dictionary of the message and the given {@link Locale}.
     *
     * @param messages A collection of messages to write.
     * @param locale A locale to write the message translations for.
     * @return A collection of Messages that were successfully written into storage.
     */
    Collection<Message> writeMessages(Collection<Message> messages, Locale locale);
}
```
Then apply an instance to a Translations:
```Java
translations.setMessageStorage(new MyCustomMessageStorage());
```
Voilà, `translations.loadLocales()` and `translations.saveLocale(...)` now use your custom storage.

## Style Storage
Messages can be read from and formed into different formats.

## MiniMessage (Default)
The default format using the Adventure MiniMessage.
```properties
a="<red>Text</red>" # <-- because MiniMessage is default format this will be parsed as MiniMessage
a="!!minimessage: <red>Text</red>"
```
```Java
String miniMessage = MY_MESSAGE.toString(MessageFormat.MINI_MESSAGE);
```

## NBT
The JSON like format that is being used by Minecraft internally

## Legacy (§)

## Legacy (&)

## Plain Text

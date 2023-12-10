This page explains how to use placeholders to render a list of objects.
The first half of the page will address pre existing lists, while the second half will explain lazy list rendering with blocking list suppliers.

## Simple Case: An existing list

Often, you simply want to render a list of elements (Strings, bools, ints, ..) in a clean way.
To do so with the Translations Framework, use the following code (example with a boolean list)
```Java
// Create a message that includes header and footer
Message ELEMENT_LIST = translations.messageBuilder("demo.list.header")
        .withDefault("Header\n<elements>\nFooter").build();

// Create a message that represents one single element of the list
Message ELEMENT_LIST_ENTRY = translations.messageBuilder("demo.list.entry")
        .withDefault("<element:'<green>true</green>':'<red>false</red>'/>").build();

ComponentLike sendStateList(List<Boolean> elements) {
    return ELEMENT_LIST.insertList(
            "elements", // <- they key that should be replaced with the list of elements. We used it in ELEMENT_LIST,
            elements, // <- pass the actual list
            element -> ELEMENT_LIST_ENTRY.insertBool("element", element) // <- define how one single element should be rendered.
    );
}
```
The code above will produce the following results:
`true, false, false` becomes
```
Header
<green>true</green>, <red>false</red>, <red>false</red>
Footer
```

## How to Set the Separator

The separator is the component that is being inserted between every two list elements.
It can easily be defined in the list tag.
`<elements>` will render with `, ` as separator, but
`<elements:'\n<gray>- </gray>'>` will start a new line for each new entry and insert the suffix `- ` in gray.

**Important**<br>
Keep in mind that the separator is not a prefix or suffix for elements, so  `\n- ` as separator to get a list will not insert a `- ` before the very first list element. To do so, you would add it to the actual element format, like so:
```properties
demo.list.header="<elements:'\n'>"
demo.list.element="<gray>- </gray><element>"
```

## Paginate a List

Lists that are made with the `insertList` method are always paginated. This means, that a specified page and page-size are being rendered. If you don't pass these values as parameter, it will make the first page as big as the whole list.

**Important**<br>
Pagination is an important feature to limit the size of the component. If you render a list with thousands of elements in one message, you might create components that are even too large to send as packet and the player will be kicked instead of receiving any message.

Here is the example from above with a pagination
```Java
// Create a message that includes header and footer
Message ELEMENT_LIST = translations.messageBuilder("demo.list.header")
        .withDefault("--- Header ---\n<elements>\n--- <page>/<pages> ---").build();

// Create a message that represents one single element of the list
Message ELEMENT_LIST_ENTRY = translations.messageBuilder("demo.list.entry")
        .withDefault("<element:'<green>true</green>':'<red>false</red>'/>").build();

ComponentLike sendStateList(List<Boolean> elements) {
    return ELEMENT_LIST.insertList(
            "elements", // <- they key that should be replaced with the list of elements. We used it in ELEMENT_LIST,
            elements, // <- pass the actual list,
            ListSection.paged(1, 3), // <- show page 0 and put 3 elements on each page
            element -> ELEMENT_LIST_ENTRY.insertBool("element", element) // <- define how one single element should be rendered.
    );
}
```
The code above will produce the following results:
`true, false, false, true, true` becomes
```
--- Header ---
<green>true</green>, <green>true</green>
--- 2/2 ---
```

## Placeholders for Existing Lists

As you can see, we used the placeholders `<page>` and `<pages>` in the previous example.
There is a set of valid placeholders for the not lazy list rendering:
Key | Description
--- | ---
has-pages | A choice tag that allows you to render a different text if only one page exists.
page | A number tag that shows the current page index counting from 1.
pages | The total page count for the given list.
next-page | The <page> tag + 1, but not bigger than <pages>.
prev-page | The <page> tag - 1, but not smaller than 1.
range | the page size.
offset | (<page> - 1) * <range>

These placeholders can be used to make clickable footers that render the next page of your list.
Pass the `<next-page>` or `<prev-page>` tag to the command and use `<click>` tags to execute the command.

Command:
```
/mylist <page>
```
```properties
# I know it looks messy but this is total control for your plugins administrators.
list="...\n<click:run_command:/mylist <prev-page>>←</click> <page>/<pages> <click:...>→</click>"
```
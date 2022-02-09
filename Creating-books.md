The GDPC toolbox contains a function to easily generate your own fancy books, as well as to place them on lecterns or in blocks with inventories!

Here is a quick example:
```py
from gdmc.toolbox import writeBook, placeLectern, placeInventoryBlock
from gdmc.interface import runCommand

# writeBook(text, title="Chronicle", author=__author__, description="I wonder what's inside?", desccolor='gold')
bookData = writeBook("It\\'s text!", "A new book", "Me!")

# placeLectern(x, y, z, bookData, facing=None)
placeLectern(0, 60, 0, bookData)

book = f'{id: "minecraft:written_book", Count: 1b, tag: {bookData}}'

# placeInventoryBlock(x, y, z, block='minecraft:chest', facing=None, items=[], replace=True)
placeInventoryBlock(0, 60, 1, items=[(3, 1, book), (4, 1, book), (5, 2, book)])

# runCommand(command)
runCommand(f"/give @a written_book{bookData}")

```

The following special characters are used for formatting the book:
- `\n`: New line
- `\f`: Form/page break

- `§0`: Black text
- `§1`: Dark blue text
- `§2`: Dark_green text
- `§3`: Dark_aqua text
- `§4`: Dark_red text
- `§5`: Dark_purple text
- `§6`: Gold text
- `§7`: Gray text
- `§8`: Dark_gray text
- `§9`: Blue text
- `§a`: Green text
- `§b`: Aqua text
- `§c`: Red text
- `§d`: Light_purple text
- `§e`: Yellow text
- `§f`: White text
- `§k`: Obfuscated text
- `§l`: **Bold** text
- `§m`: ~~Strikethrough~~ text
- `§n`: __Underline__ text
- `§o`: *Italic* text
- `§r`: Reset text formatting

- `\\\\s`: When at start of page, print page as string directly
- `\\c`: When at start of line, align text to center
- `\\r`: When at start of line, align text to right side
- `\\'`: An apostrophe (')

**IMPORTANT**: When using `\\\\s` text is directly interpreted by Minecraft, so all line breaks must be `\\\\n` to function

*NOTE: For supported special characters see the appropriate [Minecraft wiki page](https://minecraft.fandom.com/wiki/Language#Font)*

An example for more complex text might be:
```py
text = ('New line:\n'
        'Automatic sentence line breaking\n'
        'Automatic_word_line_breaking\n'
        '\\cCenter-aligned\n'
        '\\rRight-aligned\n'
        'New page:\f'
        '\f'
        '\\\\s╔══════════╗\\\\n'
        '║                      `║\\\\n'
        '║                      `║\\\\n'
        '║:   Preformatted  :║\\\\n'
        '║         Page       `║\\\\n'
        '║                      `║\\\\n'
        '║                      `║\\\\n'
        '║        ☞⛏☜       .║\\\\n'
        '║                      `║\\\\n'
        '║                      `║\\\\n'
        '║                      `║\\\\n'
        '║                      `║\\\\n'
        '║                      `║\\\\n'
        '╚══════════╝')
```
Which results in the following book (second, empty page left out):

![Image of first page](https://media.discordapp.net/attachments/702553022567284746/842982223212838922/unknown.png?width=509&height=609) ![Image of third page](https://media.discordapp.net/attachments/702553022567284746/842982467785981962/unknown.png?width=502&height=610)

If you want to align characters as nicely as I have, here is what I've been doing:
1. Open up the book in Minecraft and put in the characters (doesn't matter if they don't line up)
2. Play around with spaces to get them as close as you can
3. Count how far offset your character is in pixels
4. Use a combination of these characters to line it up
    - For offset -3 insert backquote ('`')
    - For offset -2 insert size 1 character ('.', ':' or ''')
    - For offset -1: replace last space with size 1 character and backquote
    - For offset 1: replace last space with backquote
    - For offset 2: replace last space with size 1 character
    - You can achieve any of these offsets if you're buffering with spaces so just add or subtract until you get within range
5. Copy-paste into your code!


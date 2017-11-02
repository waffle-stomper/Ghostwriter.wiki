#User Interface#

    This page was last updated on 2016-02-07 for Ghostwriter 1.8.0-1.7.3

----

![Ghostwriter UI](https://i.imgur.com/gLWjKuo.png)

----

##Saving and Loading (importing from and exporting to file)##

###Save Book###
Saves a copy of the book to your mods/Ghostwriter/SavedBooks directory.

###Load Book###
Displays a file selection GUI for you to select and load a book from a file. Once the book is loaded, you'll need to press the 'Paste Book' button to put the loaded text into your open book.

###AutoReload Book###
Functions the same as Load Book, except that the book text is automatically pasted in, and the source file is watched for changes. As soon as the file changes, the updated text will be pasted into the open book in Minecraft. This means you can edit a book in a text editor like Notepad++ and instantly see how your changes affect the book in Minecraft just by hitting save in your text editor.

###Add signature pages###
Loads the book from mods/Ghostwriter/Signatures/default.ghb and adds it to the end of the book.

----

## View As Signed / View As Unsigned ##
Toggles between the two book rendering algorithms. Signed books display differently from unsigned books, so you can see how your book will render in both states. The red text underneath the book indicates which algorithm is being used.

----

## Formatting Buttons ##
The buttons at the bottom of the screen insert the appropriate formatting character. 

----

## Cut, Copy, & Paste ##

### Copy Book and Paste Book###
Transfers the book to and from the internal clipboard. The clipboard is preserved as long as Minecraft is running, so you can copy a book, close it, then open another and paste the text into it.

### A & B ###
These are used to select a range of pages. If you want to select pages 4, 5, and 6, you'd go to page 4, hit 'A', then go to page 6 and hit 'B'.

### Cut/Copy/Paste Pages ###
If no selection has been made with the A and B buttons, these will only affect the current page. If a valid range of pages has been selected, these will cut or copy them. I believe paste will insert the cut/copied pages after the current page, but I'm not 100% sure.

### Remove Page ###
Deletes the current page.

----

### Insert Blank Page ###
Inserts a blank page. Shifts any subsequent pages one to the right.

### Remove Top Space ###
Removes whitespace from the start of the page.
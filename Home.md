# Inverted Index v0.1
April 02, 2017

## Product Overview
The world is full of text. Websites, eBooks, PDF files -- all are made up of text. As the text base of the world grows, it is only necessary that we grow with it. At Inverted Index Inc., we know one of the most important ways you interact with the text of the Internet and your computer in general is search, hence the Inverted Index v0.1 app.

**First, the boring stuff**: An Inverted Index is an Index Data Structure storing a mapping from content to location (i.e. a mapping of words or numbers to it's location in a database file).
This Data Structure is widely used in several scenarios e.g. Cell Phone Lookup (where you have a phonebook which several contacts and you type in a person's number which in turn brings out the contact details of the person associated with that number).   So, you’ve most probably used the inverted index data structure before. We are only giving it life and bringing it to you.


The Inverted Index app allows you to upload JSON files containing the documents you want indexed  and create indices for them. What this does is allow very fast text searches for indexed files. Just upload a JSON file and hit ‘Create Index’ button. That is it. We have taken care of all the complex stuff so you don’t have to. The app has a very simple user interface to boot. We know you just want to get stuff done.



## How Does it  Work?
* Click on the ‘Upload JSON’ button. Validation occurs for uploaded files. A valid JSON file is one with content whose structure is similar to this:
         ```[ {
    "title": "Alice in Wonderland",
    "text": "Alice falls into a rabbit hole and enters a world full of imagination."
  },
  {
    "title": "The Lord of the Rings: The Fellowship of the Ring.",
    "text": "An unusual alliance of man, elf, dwarf, wizard and hobbit seek to destroy a powerful ring."
  },
  {
    "title": "The Lord of the Rings: The Fellowship of the Ring.",
    "text": "An unusual alliance of man, elf, dwarf, wizard and hobbit seek to destroy a powerful ring."
  }]```

**Please take note of the specified structure. Your JSON file has to have essentially the same structure as this (the title and text fields are important).** It is not scary, really. It is just some housekeeping on our side.

* Click on the ‘Create Index’ button (it appears once you upload a valid file). A table appears displaying the inverted index for your file (essentially a list of words and documents they appear in). You can upload multiple files and create indices for each of them.
 
* Each of the files you indexed is available to be searched through. You can choose to search through each of the files separately or all of them at once.

* That is it.

## Features

In addition to the features mentioned above:
* Once you’ve created a file’s index, you can visit the app again and not have to upload and create index for it again, unless its contents have changed. Indexed files are stored. You can easily select them from the dropdown labeled ‘Recently Indexed’. You can also delete stored indices. Only a maximum of 15 indices can be displayed in ‘Recently Indexed’.

* We have, implemented, live search. We know hitting a ‘search’ button each time you type a word is annoying. You’ll see the results of your search as you type.

* Only words that exist in document are displayed. Absent words are not. We want to only show stuff that matter.

* When searching, you don’t have to type whole words. A search for ‘a’ shows all the words with ‘a’ in them.

* Duplicate files are treated as one. In the example file above, ‘The Lord of the Rings: The Fellowship of the Ring.’ is one file since the two have the same title and content. However, if documents have the same title but different contents, ‘ - copy’ is appended to the duplicate. In addition, documents with different titles but the same content are treated as separate.

**Have Questions?**
Contact us: taiwo.adedotun@andela.com

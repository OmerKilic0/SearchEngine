# Search Engine

A Java console program that builds an inverted index of words in a set of documents using a hand-written sorted linked list, and answers queries with required and excluded words.

## How it works

- Each node in the linked list holds one word and the list of documents it appears in.
- Words are lowercased, stripped of leading and trailing punctuation and kept in alphabetical order.
- A query returns the documents that contain **all** required words and **none** of the excluded words.

## Input format

The input file lists documents as a name followed by its text between `####` markers:

```
desktop
####
Lorem Ipsum is simply dummy text of the printing and typesetting industry...
####
computer
####
It is a long established fact that a reader will be distracted...
```

## Menu

| Option | Action |
| --- | --- |
| 1. Load file | Reads an input file and adds its words to the index |
| 2. Search strings | Runs a query and writes the matching document names to `out.txt` |
| 3. Remove a document | Removes a document from the index |
| 4. Clear list | Empties the index |
| 5. Exit | Quits the program |

Separate query words with a comma and a space, and put `!` before words to exclude:

```
specimen, type, !reader
```

## Running

```bash
cd SearchEngine
javac -d out src/*.java
java -cp out SearchEngine
```

Then choose **1** and enter `input.txt` to load the sample documents.

## Project structure

```
SearchEngine/
├── src/
│   ├── SearchEngine.java   # Console menu
│   ├── LinkedList.java     # Sorted word index: load, search, remove, clear
│   └── Node.java           # Word and its document list
├── input.txt               # Sample documents
└── out.txt                 # Search results
```

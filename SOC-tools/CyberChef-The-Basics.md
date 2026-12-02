# [CyberChef: The Basics](https://tryhackme.com/room/cyberchefbasics) - TryHackMe


![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | Recommended before this one: [Cryptography Basics](https://github.com/angeline-infosec/notes/blob/main/Crypto/Cryptography-Basics.md)

## What CyberChef is

CyberChef is a web app built by GCHQ, the UK's signals intelligence agency, and billed as the "Cyber Swiss Army Knife". GCHQ describes it as a simple, intuitive tool for analysing and decoding data without needing complex tools or programming languages, aimed at both technical and non-technical people. You build a recipe, which is a series of operations applied to your data in order, and the tool covers everything from simple encodings like Base64 and XOR to heavier operations like AES encryption and RSA decryption.

Source: [GCHQ announcement](https://www.gchq.gov.uk/news/cyberchef-cyber-swiss-army-knife) (primary).

## Accessing it

CyberChef runs online at [gchq.github.io/CyberChef](https://gchq.github.io/CyberChef), which only needs a browser. You can also download a release from the [GitHub releases page](https://github.com/gchq/CyberChef/releases) and run it locally or offline, and the room advises using the most stable version. I used the online version.

## The interface

The interface has four areas.

1. **Operations** is the searchable library of everything the tool can do, sorted into categories. Hovering over an operation shows a description, an example and a Wikipedia link.
2. **Recipe** is the heart of the tool, where you arrange operations and set their arguments. It can save, load and clear recipes. `BAKE!` runs the recipe on your input, and `Auto Bake` does that automatically whenever something changes.
3. **Input** is where you type, paste or drop text or files. It can add input tabs, open a folder or a file as input, clear input and output, and reset the pane layout.
4. **Output** shows the result. It can save the output to a file, copy it to the clipboard, replace the input with the output, and maximise the pane.

## Approach

The room suggests the same four steps every time. First set a clear objective, such as "I found a gibberish string and want to know if it hides a message". Then put the data in the input area and pick the operations that might help. Finally check whether the output meets the objective, and if it doesn't, go back to step 1 or 3 and try something else.

## Operations covered

| Category | Operation | What it does |
|---|---|---|
| Encryption / Encoding | From Morse Code | Turns Morse into upper case letters and digits. `- .... .-. . .- - ...` gives `THREATS` |
| Encryption / Encoding | ROT13 | Caesar rotation, 13 by default |
| Data format | To / From Base64 | Encodes raw data as ASCII Base64 and back |
| Data format | To Hex, To Decimal | Convert text to hexadecimal bytes or decimal values |
| Data format | URL Encode / URL Decode | Percent-encodes problem characters and reverses it |
| Data format | From Base85, Base58, Base62 | Other base encodings, each using its own character set |
| Extractors | Extract IP addresses, email addresses, URLs | Pull those items out of a block of text. Extract URLs needs the protocol (http, ftp) in the text |
| Date / Time | From / To UNIX Timestamp | Converts between a UNIX timestamp, the seconds since 1 January 1970 UTC, and a readable date |

Base encodings turn binary data into a text representation using a fixed set of ASCII characters. Encoding `THM` in Base64 by hand shows how it works. The three letters are `01010100 01001000 01001101` in binary, which regroups into the 6-bit chunks `010101 000100 100001 001101`. Those are 21, 4, 33 and 13, which index to `V`, `E`, `h` and `N`, so `THM` becomes `VEhN`.

## Room questions and answers

### Task 3: Navigating the Interface

I tried the Morse code example from the room in CyberChef. Running `- .... .-. . .- - ...` through From Morse Code with default settings gave `THREATS`.

| Question | Answer | Operator |
|---|---|---|
| In which area can you find "From Base64"? | Operations | None |
| Which area is considered the heart of the tool? | Recipe | None |

### Task 4: Before Anything Else

| Question | Answer | Operator |
|---|---|---|
| At which step would you determine, "What do I want to accomplish?" | 1 | None |

### Task 5: Practice, Practice, Practice

The task file was a block of text. I read through it and spotted the hidden IP address and email address directly in the text.

| Question | Answer | Operator |
|---|---|---|
| What is the hidden email address? | `hidden@hotmail.com` | Read from the task file text |
| What is the hidden IP address that ends in .232? | `102.20.11.232` | Read from the task file text |
| Which domain address starts with the letter "T"? | `tryhackme.com` | Read from the task file text |
| What is the binary value of the decimal number 78? | `01001110` | From Decimal, then To Binary (delimiter Space, byte length 8) |
| What is the URL encoded value of `https://tryhackme.com/r/careers`? | `https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Fcareers` | URL Encode with "Encode all special chars" ticked |

### Task 6: Your First Official Cook

I did not use any hints for these.

| Question | Answer | Operator |
|---|---|---|
| Using the file from Task 5, which IP starts and ends with "10"? | `10.10.2.10` | Read from the task file text |
| What is the base64 encoded value of the string "Nice Room!"? | `TmljZSBSb29tIQ==` | To Base64 |
| What is the URL decoded value for `https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Froom%2Fcyberchefbasics`? | `https://tryhackme.com/r/room/cyberchefbasics` | URL Decode |
| What is the datetime string for the Unix timestamp `1725151258`? | `Sun 1 September 2024 00:40:58 UTC` | From UNIX Timestamp |
| What is the Base85 decoded string of the value `<+oue+DGm>Ap%u7`? | `This is fun!` | From Base85 |

## Takeaways

CyberChef is quick for decoding, converting and extracting data, and chaining operations in one recipe saves repeating work by hand. The room also notes that for very large-scale processing you should use other tools.

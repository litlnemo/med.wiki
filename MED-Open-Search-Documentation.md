![MEDOpenSearchGraphic](https://github.com/user-attachments/assets/582533c3-53ee-494b-ad1f-b299a15a0a01)

# MED Open Search Documentation

## Table of contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Usage](#usage)
4. [The command-line version](#the-command-line-version)

## Introduction
MED Open Search is a standalone Mac app for easier, faster searching of the **[Middle English Dictionary](https://quod.lib.umich.edu/m/middle-english-dictionary/dictionary)**. It lets you search repeatedly and rapidly without going to the MED's search page, and if you add the related userscript, you can also go straight to the page showing the quotations without having to stop and press a button to see them.

## Installation

Double-click the zip file and it will expand to show you two files. One is the app, which you can put in your app folder like any other app. It also includes MED Open Click.user.js, which is a userscript you can run with a [userscript manager](https://en.wikipedia.org/wiki/Userscript_manager) like [Tampermonkey](https://www.tampermonkey.net) or [Greasemonkey](https://github.com/greasemonkey/greasemonkey) to provide more functionality. Check the instructions for the userscript manager you use to find out how to set up MED Open Click.user.js.

## Usage
<img width="271" alt="Screenshot 2024-08-17 at 5 18 39 PM" src="https://github.com/user-attachments/assets/10dd9da4-62be-4d40-9402-99df926f1cfd">

Launch the app. A dialog box will appear, asking you to select a directory to write your results page into. 

<img width="600" alt="Screenshot 2024-08-17 at 5 00 43 PM" src="https://github.com/user-attachments/assets/eab57eed-1e88-4272-af06-b2a1745a4d80">



Then, you'll get another dialog box, where you can type the word you want to look up. 

<img width="460" alt="Screenshot 2024-08-12 at 10 54 28 AM" src="https://github.com/user-attachments/assets/efa81b3c-12a3-4aac-88f0-63aca94228ee">


Type the word you are searching, choose a search type if necessary, and hit the enter/return key. In a moment, a web page will load.

<img width="806" alt="Screenshot 2024-08-17 at 4 58 53 PM" src="https://github.com/user-attachments/assets/090f98e4-86f8-4045-a2b9-405ec28cc504">



Then click through to the MED page of your choice.


<img width="749" alt="Screenshot 2024-08-12 at 10 01 03 AM" src="https://github.com/user-attachments/assets/01b88ab7-ed10-4bc3-8462-76e583263d95">


If you leave the app open, you can search over and over and it won't ask you to choose a directory until you quit and relaunch the app next time.

If you want the MED pages to open with all of the quotations actually showing, use MED Open Click.user.js with a userscript manager for your browser. (I use Userscripts with Safari.) The script is included in the zip file for this app.

## The command-line version

The script can be run from your command line if you're not on a Mac. You will need Python and additional libraries including PySimpleGUI, requests, and BeautifulSoup. The GUI elements should work on non-Macs when you run from the command-line, as far as I know.
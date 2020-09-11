This article attempts to be a step-by-step guide of how you turn TEI CTS XML files into PDF for in-classroom use or personal reading enjoyment. While I try to be as detailed as possible, some familiarity with the terminal/command line of your operating system is advantageous! This is also just one of many ways of how you can achieve the transformation. I hope that this guide also inspires instructors to use OGL and Perseus texts to create course readings for their class.

## From Where-To-Where Summary (AKA "Why am I reading this?")

1. This is the XML file downloaded from PerseusDL: https://raw.githubusercontent.com/ThomasK81/MarkDownOutputFromFirst1K/master/PDFExampleFromGuide/tlg0003.tlg001.perseus-grc2.xml
2. We will use TEItoCEX to create this MarkDown file: https://raw.githubusercontent.com/ThomasK81/MarkDownOutputFromFirst1K/master/PDFExampleFromGuide/tlg0003.tlg001.perseus-grc2.md
3. We then will use the created MarkDown file and pandoc to **create this PDF file**: https://github.com/ThomasK81/MarkDownOutputFromFirst1K/blob/master/PDFExampleFromGuide/tlg0003.tlg001.perseus-grc2.pdf

## Recommended Prerequisites

1. A good text editor (e.g. https://code.visualstudio.com). You can use the command line / terminal for pandoc which I personally prefer.
2. Pandoc (https://pandoc.org)
3. Not all fonts deal nicely with Greek characters. I recommend [Noto Serif](https://fonts.google.com/specimen/Noto+Serif?query=Noto). If you want to use a different font, please modify the pandoc command at the end of this guideline accordingly.

## Step 1: Preparing the files and folders

1. Locate the XML file(s) that are of interest in one of the many Perseus / OGL repos (e.g. https://github.com/PerseusDL/canonical-greekLit or https://github.com/OpenGreekAndLatin/First1KGreek).
2. Download the files (you can also clone whole repos if you are familiar with git).
3. Save them in a working folder in a subfolder (e.g. `\downloadedXMLfiles\data\`).
4. Create a subfolder `CustomLaTeX` and place a file called `cover.tex` and a file called `cover.png` into it (feel free to use the one from this repository (https://github.com/ThomasK81/MarkDownOutputFromFirst1K/tree/master/PDFExampleFromGuide/CustomLateX); this is just an example to show how you can modify the look of the PDF).
5. Download the latest release (`binary.zip`) from https://github.com/ThomasK81/TEItoCEX/releases and put the app that corresponds to your operating system in the parent folder.

## Step 2: Producing MarkDown file(s)

1. Execute `TEItoCEX` with the flags `x -Markdown`. For instance on a Mac run `./TEItoCEX-OSX x -Markdown` on the parent folder where the TEItoCEX app and your files are located.
    - **Special Steps needed for macOS Catalina and newer:** a. Try to run the code, it will come with a message that the app is not verified (I have applied for a developer key with Apple to address this) and the system will offer to move the app into the bin for you (don't move it into the bin); b. go to your security settings and under the tab "general" you can give the app permission to open anyway; c. run the code again and confirm to Apple one more time that you really want to run this app (side note: I do like that Apple takes protecting its users seriously; sorry for the extra steps though).  
2. After you have done this. There will be a new folder `TEITOCEX_OUTPUT`. There you will find your Markdown files.
3. Move the subfolder `CustomLaTeX` folder into the `TEITOCEX_OUTPUT` folder.


## Step 3: Use Pandoc to create a PDF
1. Open the generated MarkDown file with the text editor of your choosing (I use VS Code).
2. Edit it as you like. If you use the `cover.tex` and `cover.png` above, you need to add `\usepackage{graphicx}` and `\usepackage[type={CC}, modifier={by-sa}, version={4.0}]{doclicense}` to the header, so it looks like this:
```
header-includes: | 
  \usepackage{fancyhdr}
  \usepackage{graphicx}
  \usepackage[type={CC}, modifier={by-sa}, version={4.0}]{doclicense}
	\pagestyle{fancy}
	\fancyhead[CO,CE]{}
	\fancyfoot[CO,CE]{OGL Edition, CC-BY-SA 4.0}
	\fancyfoot[LE,RO]{\thepage}
```
3. If you use the `cover.tex` feel free to edit that too.
4. You can either add the pandoc plugin to your instance of VS Code (the new better maintained one here: https://github.com/ChrisChinchilla/vscode-pandoc ; it is available for free via the VS Code marketplace) or use the command line. If you want to use VS Code (in any case you need to have pandoc installed):
    - go to pandoc settings in VS Code (once you click on preferences>settings just search for pandoc; 
    - add `--table-of-contents --toc-depth=2 --pdf-engine=xelatex --from=markdown -V mainfont="NotoSerif" -V documentclass=report -V fontsize=12pt --include-before-body CustomLaTeX/cover.tex` to the option "PDF Opt String";
    - start up the "command palette" under "view"; start to type "pandoc" and execute "Pandoc Render" with the "PDF" option.
5. If you do not want to use VS-Code and you are familiar with pandoc you can use it via terminal/command line with the following flags: `--table-of-contents --toc-depth=2 --pdf-engine=xelatex --from=markdown -V mainfont="NotoSerif" -V documentclass=report -V fontsize=12pt --include-before-body CustomLaTeX/cover.tex`.
6. An easier example without a cover page:
`pandoc /TEITOCEX_OUTPUT/tlg0003.tlg001.perseus-grc2.md --pdf-engine=xelatex -o out.pdf --table-of-contents --toc-depth=2 --pdf-engine=xelatex --from=markdown -V mainfont="NotoSerif" -V documentclass=report -V fontsize=12pt` 
7. Enjoy your PDF!


**All of this are just recommendations. Feel free to modify to your hearts content.**
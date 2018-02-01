# Welcome to the CSVTransformer wiki!

## Use CSVTransformer to change the separator used in a text Separated Values file

This program is Free and Open Source. Developed with .NET Framework 4.6.2, C# and VS 2015. First release Feb 2018

### command line usage: 
type CSVTransformer.exe to get help:

CSV Transformer 1.0.0.0
(c) 2018 Franck Gaspoz http://franckgaspoz.fr

command line syntax: inputFile inputFileFormat outputFile outputFileFormat [opts]

inputFileFormat,outputFileFormat: comma | semicolon | tab | space

opts :

-q : supress all outputs except errors

### example:

`CSVTransformer input.csv comma output.txt tab -q`

### how to get it ?

* Clone the GIT repository to your computer
* copy /bin/debug/CSVTransformer.exe and /bin/debug/CSVTransformer.exe.config to your binaries dos folder or anywhere you want, and use the command line tool from shell console
* or open CSVTransformer.csproj in Visual Studio (2015 and above) and edit/compile it

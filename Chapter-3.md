# **How to install Geneid**

* * *

  
[INDEX](https://github.com/Victorg1999/geneid/wiki) · . [Extracting the distribution](#extract) · . [Geneid file listing](#list) · . [Compiling Geneid code](#compilation)  
  
***


## Extracting the distribution

Geneid distribution contains several directories and files. **Source code and documentation files are included in the distribution, as well as parameters file and other extra information.**  

The distribution os archived and compressed in a single file using the Linux command \[tar -zcvf\] . The compressed filename is geneid.tar.gz. geneid files can be extracted following these instructions:

1.  Type \[gzip -d geneid.tar.gz\]
2.  Type \[tar -xvf geneid.tar\]

Under Linux, try:

1.  Type \[tar -zxvf geneid.tar.gz\]

After executing those commands, the directory geneid will have been created in your current working directory.

## Geneid file listing

Geneid distribution contains the following things:

*   **bin/**  
    Binaries will be stored over there.  
      
    
*   **docs/**  
    HTML documentation. Open the index.html page.  
      
    
*   **include/**  
    Geneid header file called geneid.h.  
      
    
*   **objects/**  
    Object files will be stored over there.  
      
    
*   **params/**  
    Different parameters files are provided. Select the proper one according to the organism to which the input sequence belongs.  
      
    
*   **samples/**  
    Some FASTA sequences as examples (E. Blanco, G. Parra and R. Guigo. _Using geneid to Identify Genes._ In A. D. Baxevanis and D. B. Davison, chief editors: Current Protocols in Bioinformatics. Volume 1, Unit 4.3. John Wiley & Sons Inc., New York, 2002. ISBN: 0-471-25093-7.)  
      
    
*   **src/**  
    Geneid source code.  
      
    
*   **GNULicense**  
    This software has been registered under this license. Copy of the license.  
      
    
*   **Makefile**  
    Makefile to build geneid binary.  
      
    
*   **README**  
    This file contains information about how to install and run the program, and other more recent information.

## Compiling Geneid Code

Enter the geneid directory and then, to build the binary file use the make tool:

1.  Type \[cd geneid\]
2.  Type \[make\]

The binary geneid will have been created into the bin directory. Type \[bin/geneid -h\] to test the file has been properly built.

  
[Previous Chapter](https://github.com/Victorg1999/geneid/wiki/Chapter-2) · . [Next Chaprter](https://github.com/Victorg1999/geneid/wiki/Chapter-4)  
  
[Back to top](#top)

Enrique Blanco Garcia © 2003
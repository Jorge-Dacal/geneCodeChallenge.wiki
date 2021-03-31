Table of Contents
=================
  * [Introduction](#Introduction)
  * [Classes](#Classes)
    * [Codon](#Codon)
    * [Gene](#Gene)
    * [CommentAndIgnoreCharacters](#CommentAndIgnoreCharacters)
  * [Service Use Cases](#Service-Use-Cases)
    * [Select File](#Select-File)
    * [Next Gen](#Next-Gen)
  * [Execution and Coverage](#Execution-and-Coverage)
  * [Continue reading the Story](#Continue-reading-the-Story)

# Introduction

In the previous chapter we was watching what was the [RNA Sequences Controller](RNA-Sequences-Controller) of this service and with it we have all ready defined to start working on the Unit Tests.

In this page we are going to see what are going to be the unit tests cases for the _"Classes"_ and the _"Service: Use Cases"_.

# Classes

## Codon

**These are the unit test that our program must have to validate the correct functionality of the class**:
 - Add a valid sequence to codon.
 - Create a valid codon.
 - Try to create a codon with a bad sequence with a non nucleotid character.
 - Try to add an invalid sequence with an invalid character to codon and check that codons continue equal.
 - Try to add an invalid sequence to codon and check that codons is equal. One that contains a character that is not nucleotide and another that have more lenght.
 - Add a valid nucleotide to codon.
 - Try to add an invalid nucleotide to codon.
 - Try to add a valid nucleotide when codon is complete.
 - Check that codon is not completed.
 - Check that codon is comleted.
 - Codon is a stop codon.
 - Codon is not a stop codon.

_To find more information about how this class you can see it in the [RNA Sequence Model: Codon](RNA-Sequences-Model#Codon)_

## Gene

**These are the unit test that our program must have to validate the correct functionality of the class**:
 - Add an valid codon to gene.
 - Try to add a codon that is not complete.
 - Try to add noise adding a stop codon when the gene is empty.
 - Create a valid gene with a valid list of codons.
 - Gene is complete.
 - Gene is not complete.
 - Try to add a codon when the gene is complete.
 - Try to create a gene with a list of codons that contains more codons after an stop codon.

_To find more information about how this class you can see it in the [RNA Sequence Model: Gene](RNA-Sequences-Model#Gene)_

## Comment And Ignore Characters

**These are the unit test that our program must have to validate the correct functionality of the class**:
 - Try with a character that must not be ignored.
 - CarriageReturn, witheSpace and tab characters must be ignored.
 - Comments works and ignore the charactes even if they were not normally.
 - Comments ends with an endline and the next character is not ignored.
 - Try that comment cannot start at mid sentence.
 - Comment can start after endline.

_To find more information about how this class you can see it in the [RNA Sequence Model: Comment And Ignore Characters](RNA-Sequences-Model#Comment-And-Ignore-Characters)_

# Service Use Cases

## Select File

**These are the unit test that our program must have to validate the correct functionality of the use case**:
 - Try to set a file that not exist.
 - Set a valid file and read it byte to byte until the end.

_To find more information about how this class you can see it in the [RNA Sequences Service: Select File](RNA-Sequences-Service#Select-File)_

## Next Gen

**These are the unit test that our program must have to validate the correct functionality of the use case**:
 - Try to use getNextGene before to set the file to be analyzed.
 - Try to use getNextGene after to set a File that contains a not valid character.
 - Try to use getNextGene after to set a File that contains a comment character in middle of the line.
 - Use getNextGene to obtain the next Genes until the end of a file that contains 3 genes.

_To find more information about how this class you can see it in the [RNA Sequences Service: Next Gen](RNA-Sequences-Service#Next-Gen)_

# Execution and Coverage

Now that we have all defined and also implemented this are the results of the Unit Tests. It has been obtained running the tests with the next command:
```
npm run test:cov
```

The results has been this:

![Test_Results_v1.0.0.jpg](https://raw.githubusercontent.com/Jorge-Dacal/geneCodeChallenge/main/images/Test_Results_v1.0.0.jpg)

As you can see, practically all the code is covered with the defined test cases. The only that is not covered are things that should be skipped. Because the DTO clases do not have a logic that should be tested and the service and the controller have functions that do not do nothing more than call another functions that are already tested.

# Continue reading the Story

Now that we have the Unit Tests, is time to go to the last chapter of this service, the [RNA Sequences Postman](RNA-Sequences-Postman) collection to test the application running in your local machine or a real server.
Table of Contents
=================
  * [Introduction](#Introduction)
  * [Enums](#Enums)
    * [Nucleotides](#Nucleotides)
    * [Stop Codon](#Stop-Codon)
  * [Classes](#Classes)
    * [Codon](#Codon)
    * [Gene](#Gene)
    * [CommentAndIgnoreCharacters](#CommentAndIgnoreCharacters)
  * [DTOs (Data Transfer Object)](#DTOs-Data-Transfer-Object)
    * [File RNA Sequence Dto](#File-RNA-Sequence-Dto)
    * [Process RNA Sequence Dto](#Process-RNA-Sequence-Dto)
  * [Continue reading the Story](#Continue-reading-the-Story)

# Introduction

The story begins by telling how we started to design the model of the RNA Sequences Service of the application. In this wiki page we are going to talk and describe everything about it.

Remember that all the classes and methods have been commented in the code, but here we are going to explain how we did, showing the pre-definition of the problem that must be converted in the public methods of each element and explaining the rules of how they work.

The model used for this solution consists of the following.

# Enums

First of all we need to define what are the nucleotides and what is an stop codon.

To implement it in our project we use the following _enums_ that ensure that they cannot contain a different value:

## Nucleotides

The four nucleotides found in mRNA are called A, U, G, and C. Then the _enum_ that we use is:

```
src/rnaSequences/model/enum/nucleotides.enum.ts
Nucleotides {
  a = "a",
  u = "u",
  g = "g",
  c = "c"
}
```

## Stop Codon

There are commonly three possible stop codons in mRNA: UAG, UGA and UAA. For this reason our _enum_ is:
```
src/rnaSequences/model/enum/stopCodons.enum.ts
StopCodons {
  uag = "uag",
  uga = "uga", 
  uaa = "uaa"
}
```

# Classes

Now that we know what is a Nucleotide and what is an Stop Codon we can start to define the classes:

## Codon

The sequence of mRNA is broken into a series of three nucleotide units known as “codons”. With it we can conclude then that a codon must be a valid sequence of only three nucleotides.

For this reason we create a class that let you to do the next:
```
src/rnaSequences/model/codon.ts
Codon {
  constructor(private sequence?: string)
  addNucleotide(nucleotide: string): void
  setSequence(sequence: string): void
  isStopCodon(): boolean
  isComplete(): boolean
  getSequence(): string
}
```
**It should be noted that for this class:**
 - You have a method to check if the codon have 3 nucleotides and is complete.
 - You can only add nucleotides and not other things to the sequence and only if the codon is not complete.
 - Does not allow you to create an invalid codon or set an invalid sequence using the constructor or the setSecuence methods. Characters other than nucleotides may not be used or have more than three nucleotides.
 - You have a method to know if the codon is an stop codon.
 - The class have 12 unit test to confirm that everything is working properly.
   - Add a valid secuence to codon.
   - Create a valid codon.
   - Try to create a codon with a bad sequence with a non nucleotid character.
   - Try to add an invalid secuence with an invalid character to codon and check that codons continue equal.
   - Try to add an invalid secuence to codon and check that codons is equal. One that contains a character that is not nucleotide and another that have more lenght.
   - Add a valid nucleotide to codon.
   - Try to add an invalid nucleotide to codon.
   - Try to add a valid nucleotide when codon is complete.
   - Check that codon is not completed.
   - Check that codon is comleted.
   - Codon is a stop codon.
   - Codon is not a stop codon.

## Gene

Now that we define what is a codon, we need to continue with the genes.

A gene is a list of codons that ends with an stop codon, also in the mRNA sequences could be a noise with a sequence of only an stop codon, this must be ignored for this reason a gene must be start for a codon that is not an stop codon and once time an stop codon is added the gene is complete and cannot have more codons.

With all these definitions we create a class that let you to do the next:
```
src/rnaSequences/model/gene.ts
Gene {
  constructor(private codons?: Codon[])
  addCodon(codon: Codon): void
  isComplete(): boolean
  getCodons(): Codon[]
}
```
**It should be noted that for this class:**
 - You have a method to check if the gene finish with an stop codon and is complete.
 - You can only add codons to the gene if the gene is not complete.
 - You can only add codons to the gene if the codon is completed with 3 nucleotides.
 - You can only add an stop codon if the gene have at least one codon to avoid the noise of the sequences.
 - Does not allow you to create an invalid gene using the constructor.
 - The class have 8 unit test to confirm that everything is working properly.
   - Add an valid codon to gene.
   - Try to add a codon that is not complete.
   - Try to add noise adding a stop codon when the gene is empty.
   - Create a valid gene with a valid list of codons.
   - Gene is complete.
   - Gene is not complete.
   - Try to add a codon when the gene is complete.
   - Try to create a gene with a list of codons that contains more codons after an stop codon.

## CommentAndIgnoreCharacters

Now that we know what is a nucleotide, a codon, a stop codon and a gene it is time to start thinking about the format of the data to be sent to us.

The definition of the requirements told us that the input string is typically generated by automatic sequencing of mRNA. In the industry there is a standard to include metadata and comments to these files by adding lines prefixed with “>” (greater then) character. All data after that character until the end of the line can be ignored. The remaining data in the input string may contain whitespace characters (space, tab, linefeed, Unicode whitespace) which have no semantic meaning and should be ignored.

For this reason the information that we will receive there may be comments and characters that should be ignored and here we are goin to define a class that let us to know if a comment starts, if we are on comment, if the comment has end or if the character read is a character that must be Ignored like endline, whitespace, tab and carriage return.

With all these information we create the next class:
```
CommentAndIgnoreCharacters {
  constructor()
  characterMustBeIgnored(c: string): boolean
}
```
**It should be noted that for this class:**
 - Endline, whitespace, tab and carriage return always return true.
 - Only accept comments at the start of the line, for this reason if the character was > at the start of the line return true.
 - When a comment start, all the next characters are ignored and return true until the next endline that mark the end of the comment.
 - The rest of situations return false to indicate that the character must not to be ignored.
 - The class have 6 unit test to confirm that everything is working properly.
   - Try with a character that must not be ignored.
   - CarriageReturn, witheSpace and tab characters must be ignored.
   - Comments works and ignore the charactes even if they were not normally.
   - Comments ends with an endline and the next character is not ignored.
   - Try that comment cannot start at mid sentence.
   - Comment can start after endline.

# DTOs (Data Transfer Object)

Now that we have defined how should be all the classes, is time to start to define what are the DTOs that we age going to need.

## File RNA Sequence Dto

We will start by defining the class that will contain the object that we will receive to start analyzing the mRNA sequences.

For this challenge we has been decided to use local files and the only thing that will be needed is the path where the file to be analyzed is located. This could be improved in the future by adding a use case for uploading a file to the server. But for the moment our service expects to obtain the following object to know which file should be analyzed:
```
src/rnaSequences/model/dto/file-rnaSequence.dto.ts
{
  rnafilepath: string;
}
```

## Process RNA Sequence Dto

The only thing that remains to be defined is the object that will be returned when the service is invoked.

For this we decided to start creating an object containing a list of genes with all the genes extracted from the file. But this was changed at the second part of the challenge, because as the definition said _"as automatic gene sequencing can generate very large datasets, into the hundreds of megabytes, a the function processing the entire data set is not scalable. Therefore, the intention is to create a mechanism (optionally but not necessarily using the first function) which processes the input data as a "stream" instead of a string (type of the stream up to the implementation)._"

With this new requirement we changed a little bit the operation of the service so that you could now set the file to be analyzed and ask for the next gene that apear on it.

With this new definition the object that the application will return when a new gene is requested is the following:
```
src/rnaSequences/model/dto/process-rnaSequence.dto.ts
{
  gene: Gene,
  next: boolean
}
```
_You can see more information about the object Gene that is described more up in the [Gene](#Gene) class._

But this DTO is not a simple definition of what is going to be returned, it also has the next methods to ensure that the data to be returned is good:
```
src/rnaSequences/model/dto/process-rnaSequence.dto.ts
{
  constructor(
    private gene?: Gene,
    private next?: boolean
  )
  setGene(gene: Gene): void
  getGene(): Gene
  hasNext(): boolean
  complete(): boolean
}
```
**It should be noted that for this DTO:**
 - Can only set a gene that is complete in both the function setGene and the constructor.
 - You can check with hasNext if the file is not finished and there may be more genes.
 - The complete method set has next to false to indicate that the file is finished.

# Continue reading the Story

Now that we have the model defined, the story continues with the definition of the [RNA Sequences Service](RNA-Sequences-Service).
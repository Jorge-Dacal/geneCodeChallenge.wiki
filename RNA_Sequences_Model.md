* auto-gen TOC:
{:toc}

The model used for this solution consists of the following.

First of all we need to define the valid nucleotides and what is an stop codon. To do that we have to enum clases:
# Enums

## Nucleotides and what is a Stop Codon


```
src/rnaSequences/model/enum/nucleotides.enum.ts
src/rnaSequences/model/enum/stopCodons.enum.ts

# Classes
```

## Codons

The next was defined what is a codon, that it must be a valid sequence of only three nucleotides. For this reason we create a class that let you to do the next:
```
src/rnaSequences/model/codon.ts
constructor(private sequence?: string)
public addNucleotide(nucleotide: string): void
public setSequence(sequence: string): void
public isStopCodon(): boolean
public isComplete(): boolean
public getSequence(): string
```
**It should be noted that this class:**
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

## Genes

A gene is a list of codons that ends with an stop codon, also in the rna sequences could be a noise with a sequence of only an stop codon, this must be ignored for this reason a gene must be start for a codon that is not an stop codon and once time an stop codon is added the gen is complete and cannot have more codons. With all these definitions we create a class that let you to do the next:
```
src/rnaSequences/model/gene.ts
constructor(private codons?: Codon[])
public addCodon(codon: Codon): void
public isComplete(): boolean
public getCodons(): Codon[]
```
**It should be noted that this class:**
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

Here we are goin to define a class that let us to know if a comment starts, if we are on comment, if the comment has end or if the character read is a character that must be Ignored like endline, whitespace, tab and carriage return. With all these we create the next class:
```
constructor()
public characterMustBeIgnored(c: string): boolean
```
**It should be noted that this class:**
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

# Dtos

## file-rnaSequence
Is used to send the path of the file to be analyzed by the application.
```
src/rnaSequences/model/dto/file-rnaSequence.dto.ts
{
  rnafilepath: string;
}
```

## process-rnaSequence
Used to return each gene found in the file.
```
{
  gene: Gene,
  next: boolean
}
```
This dto is not a simple definition of what is going to be recived, it also has the next methodes:
```
src/rnaSequences/model/dto/process-rnaSequence.dto.ts
constructor(
    private gene?: Gene,
    private next?: boolean
)
public setGene(gene: Gene): void
public getGene(): Gene
public hasNext(): boolean
public complete(): boolean
```
 - Can only set a gene that is complete in both the function setGene and the constructor.
 - You can check with hasNext if the file is not finished and there may be more genes.
 - The complete method set has next to false to indicate that the file is finished.
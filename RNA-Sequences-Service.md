Table of Contents
=================
  * [Introduction](#Introduction)
  * [Use Cases](#Use-Cases)
    * [Get Help](#Get-Help)
    * [Select File](#Select-File)
    * [Next Gen](#Next-Gen)
  * [Service Summary](#Service-Summary)
  * [Continue reading the Story](#Continue-reading-the-Story)

# Introduction

In the previous chapters we was watching what was:
* The [RNA Sequences Model](RNA-Sequences-Model).
* The [RNA Sequences Controller](RNA-Sequences-Controller).

In the previous chapter we was watching what was [the model](RNA-Sequences-Model) of this Service and now that we have it finished it is time to talk and describe everything about the Service.

Remember that all the clases and methods have been commented in the code, but here we are going to explain how we did, showing the pre-definition of the problem that must be converted in the public methods of each element and explaining the rules of how they work.

The service used for this solution consists of the following.

# Use Cases

A service must be divided into use cases, and this one in particular at the beginning had two, but when reaching part two of the challenge the requirements was changed and at the end it has three, which are the following:

## Get Help

This use case was not in the definition of the problem posed, but we believe that it is good to have a method to obtain a manual of how the service is used.

This could be for example the swagger of the service but in our case, what we are going to return is a text with the explanation of how to use it. El cual es el siguiente:
```
Hello,

To process your rna sequences you must invoke the endpoint of ./selectFile it as a POST and send the filepath in body like follows:
{
  "rnafilepath": "your file path";
}

Once you have charged your file, you can get the next gene of it invoking the endpoint of ./nextGene and it returns the next object:
{
  gene: Gene;
  hasNext: boolean;
}
```

## Select File

The next use case we had to specify was to select a file, since without it, we could not analyze anything.

At first we had a use case that select the file and returned all the gene sequences found in the file, but when we go to the second part of the challenge, it was modified to only initialize the file to be analyzed later with the next Gene use case.

For this reason that service only create an Stream that points to the file that it obtains as a parameter. On the end the use case do the next:
```
src/rnaSequences/services/use-case/selectFile.use-case.ts
{
  createReadStream(rnafilepath: string): ReadStream
}
```
**It should be noted that for this use case:**
* Do not let you to set a file that do not exist and it throw a _"File Not Found Exception"_.

## Next Gen

And with this use case we come to the most important part, how we are going to process the sequences that the file provide to us. As we told before, at the beginning it was different and when you selected a file the applications return an object with all the entire sequenced analyzed as we explain in the [previous chapter](RNA-Sequences-Model#process-rna-sequence-dto).

Now this use case can set which is the stream that points to the file that is going to be read and a method to reads it byte by byte from the point where it was previously left until it found an stop codon, it found an error in the file or it found the end of the file, and obviously if it had not started reading it reads from the beginning. On the end the use case do the next:
```
src/rnaSequences/services/use-case/nextGene.use-case.ts
{
  setGeneratorSecuence(readStream: ReadStream): void
  getNextGene(): ProcessRNASequenceDto 
}
```
**It should be noted that for this use case:**
* About _"setGeneratorSecuence"_:
  * You can start it adding a new stream of the file using the _"setGeneratorSecunce"_ and each time that is called all values are reset to the initial state because the file to analyze is a new file.
* About _"getNextGene"_:
  * If you try to use it and you do not set a valid _"generatorSecuence"_ with _"setGeneratorSecunce"_, an _"File Not Load Exception"_ is throw.
  * It analyze the stream byte by byte and is generating a Gene until it found a complete Gene, an error or the end of the file.
    * If any error occurs during data processing of the stream, an _RNA Sequence Data Exception_ is thrown.
    * Every nucleotide read is added to a codon.
      * Every time that it found a complete codon it is added to a gene and set it as a new empty codon.
      * If the gene is complete, yield it and save all the current status until the next execution that should start with a new empty gene.
* Each time that an error is found processing the stream all values are reset to the initial state and the _"generatorSecuence"_ is set to undefined because now there is no file to analyze.

# Service Summary
```
src/rnaSequences/services/rnaSequences.service.ts
RNASequencesService {
  getHelp(): string
  setSelectFile(rnafilepath: string): void
  getNextGene(): ProcessRNASequenceDto
}
```

# Continue reading the Story

Now that we have the service defined, we see that we are talking about some exceptions but we have not defined them. For these reason the story continues with the definition of the [RNA Sequences Exceptions](RNA-Sequences-Exceptions).
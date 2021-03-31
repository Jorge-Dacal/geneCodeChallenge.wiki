Table of Contents
=================
  * [Introduction](#Introduction)
  * [Tests]
    * [Get Help](#Get-Help)
    * [Select File and use Next Gene](#Select-File-and-use-NextGene)
      * [Valid mRNA Sequence](#Valid-mRNA-Sequence)
      * [Try to use Next Gene without setting a file](#Try-to-use-Next-Gene-without-setting-a-file)
      * [Set a file with an invalid character](#Set-a-file-with-an-invalid-character)
      * [Set a file with an invalid comment in mid sequence](#Set-a-file-with-an-invalid-comment-in-mid-sequence)

## Try to Select File that not exist
    * [Get Help](#Get-Help)
  * [More About Postman](#More-About-Postman)
  * [Continue reading the Story](#Continue-reading-the-Story)

# Introduction

We have seen everything about the RNA Sequence Service, and now is time to provide a Postman file that you can import to test the correct functionality of every use case of this service.

You can found this file in the repository, in the next path:
```
test/Postman/Code Challenge ARN.postman_collection.json
```

You only need to import it and test all that you want. Yo can import doing click on the top bar menu and then you have a collection with all the use cases ready to play with it and start the testing.

![importCollection.jpg](./images/importCollection.jpg)

# Tests

## Get Help

You can select it in the left collection menu, entering on the _"Get Help"_ folder and select it. Then you can launch it pressing the _"send"_ blue button that is at the right side and you can see that the result is as expected with the information about how to use the service.

![getHelp.jpg](./images/getHelp.jpg)

## Select File and use Next Gene

### Valid mRNA Sequence

In this case we are going to use Select file to set a valid file that is located in the code in the next path `./test/rnaSequences/files/simpleSequence.txt` and contains the next information:
```
aaa uag ccc uag uuu uag
```
The expected result of this test is use Next Gene 4 times to obtain 3 gene sequences and a final empty sequence that indicates that the file is finished.

To do it, first of all we can select it using the collection again but this time the folder that we want to use is the _"Select File"_ and launch it with the _"send"_ button.

![selectFile.jpg](./images/selectFile.jpg)

Once we have selected it we need to use the Next Gene that is on the collection in the folder _"Next Gene"_, select it and launch it with the _"send"_ button and as you can see the results are as expected:

  * The first is _"aaa uag"_ and have the parameter _"next"_ to _"true"_ indicating that there is more file to be analyzed.
  ![nextGen1.jpg](./images/nextGen1.jpg)
  * The second is _"ccc uag"_ and _"next"_ continue to _"true"_.
  ![nextGen2.jpg](./images/nextGen2.jpg)
  * The third is _"uuu uag"_ and _"next"_ continue to _"true"_. This happens because even though we do not see it, the file still contains an end-of-file character.
  ![nextGen3.jpg](./images/nextGen3.jpg)
  * The fourth is has the gene empty and _"next"_ is _"false"_ because there are no more characters to read in the files.
  ![nextGen-endFile.jpg](./images/nextGen-endFile.jpg)

### Try to use Next Gene without setting a file

Now that we finish the previous sequence, a new file must be set and if we try to obtain another Gene again it must be return to us an error.
![nextGen-fileNotSet.jpg](./images/nextGen-fileNotSet.jpg)

### Set a file with an invalid character

In this case we are going to use Select file to set file with the invalid character _"j"_ that is located in the code in the next path `./test/rnaSequences/files/invalidCharacter-j.txt` and contains the next information:
```
aug gcc jag
```
The expected result of this test is that the code is going to found a j character when we use Next Gene and it must return to us an error.

To do that, first we need to select the test in the collection at the left menu, it is inside the "_Select File_" folder and then inside the _"Invalid Files"_ folder. Launch it using the _"send"_ button and you can see that the file has been set correctly.
![selectFile-invalidCharacterJ.jpg](./images/selectFile-invalidCharacterJ.jpg)

But this time, when we run the Next Gene, it is going to fail and return to as the error.
![nextGen-withInvalidCharacterJ.jpg](./images/nextGen-withInvalidCharacterJ.jpg)

### Set a file with an invalid comment in mid sequence

Similar to the previous case we are going to use Select file to set file with an invalid comment that is in mid of the sequence. This file is located in the code in the next path `./test/rnaSequences/files/invalidCommentInMidSequence.txt` and contains the next information:
```
aug gcc >ag
```
The expected result of this test is that the code is going to found a > and is not valid because comment must start at the beginning of the line. For this reason when we use Next Gene it must return to us an error.

To do that, first we need to select the test in the collection at the left menu, it is inside the "_Select File_" folder and then inside the _"Invalid Files"_ folder. Launch it using the _"send"_ button and you can see that the file has been set correctly.
![selectFile-invalidCommentInMidSequence.jpg](./images/selectFile-invalidCommentInMidSequence.jpg)

Again, when we run the Next Gene, it is going to fail and return to as the error.
![nextGen-withInvalidCommentInMidSequence.jpg](./images/nextGen-withInvalidCommentInMidSequence.jpg)

## Try to Select File that not exist

In this case we are going to try to select a file that not exist. To do it whe are going to use the test in the collection at the left menu, it is inside the "_Select File_" folder and then inside the _"Invalid Files"_ folder. Launch it using the _"send"_ button and you can see that it returns an error.

![selectFile-fileNotExist.jpg](./images/selectFile-fileNotExist.jpg)

# More About Postman

To learn how to use Postman you can follow the [Official Postman Documentation](https://learning.postman.com/docs/getting-started/introduction/)

# Continue reading the Story

With these tests, the correct operation of the application is demonstrated and it is ready to be deployed in production.

And that's all folks. I hope you enjoy it.

See you on the next challenge.
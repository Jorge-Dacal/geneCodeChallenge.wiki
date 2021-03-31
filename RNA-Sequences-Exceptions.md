Table of Contents
=================
  * [Introduction](#Introduction)
  * [Http Exceptions](#Http-Exception)
    * [File Not Found](#File-Not-Found)
    * [File Not Load](#File-Not-Load)
    * [RNA Sequence Data](#RNA-Sequence-Data)
  * [Continue reading the Story](#Continue-reading-the-Story)

# Introduction

In the previous chapter we was watching what was the [RNA Sequences Service](RNA-Sequences-Service) but there we see that we were talking about some exceptions but we have not defined them. For these reason the story continues with the definition of them.

# Http Exceptions

Here we have all the http exceptions that the RNA Sequences Service is going to throw and all of them must be explicit with what was the error that cause the exception and like in some cases it could be raised by different things, some of them have a parameters in the constructor that are represented on the error message like a variable $nameOfParameter.

## File Not Found

This Exception must be throw when the filed added to be analyzed do not exist or cannot be read. The object returned is:
```
src/rnaSequences/exceptions/fileNotFound.exception.ts
FileNotFoundException {
  constructor(path: String) {
    status: HttpStatus.NOT_FOUND,
    error: "ERROR: The RNA File not found in path: $path"
  }
}
```

## File Not Load

This Exception must be throw when a next gene is requested but the file has not been set. The object returned is:
```
src/rnaSequences/exceptions/fileNotLoad.exception.ts
FileNotLoadException {
  constructor(e: Error) {
    status: HttpStatus.BAD_REQUEST,
    error: "ERROR: The RNA File has not been charged."
  }
}
```

## RNA Sequence Data

This Exception must be throw when an error occurs in processing the genes file. The object returned is:
```
src/rnaSequences/exceptions/invalidRNASequenceData.exception.ts
RNASequenceDataException {
  constructor(e: Error) {
    status: HttpStatus.UNPROCESSABLE_ENTITY,
    error: "ERROR: The RNA Sequence cannot be processed. DETAILS:\n  $e.message"
  }
}
```

# Continue reading the Story

Now that we have the service defined, and also the exceptions we need to define a controller to expose our services by endpoints to be consumed by other services or applications. For these reason the story continues with the definition of the [RNA Sequences Controller](RNA-Sequences-Controller).
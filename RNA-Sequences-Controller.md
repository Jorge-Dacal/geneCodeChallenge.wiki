Table of Contents
=================
  * [Introduction](#Introduction)
  * [Controller](#Controller)
    * [Get](#Get)
      * [Help](#Help)
      * [Next Gen](#Next-Gen)
    * [Post](#Post)
      * [Select File](#Select-File)
  * [Continue reading the Story](#Continue-reading-the-Story)

# Introduction

In the previous chapter we was watching what was the [RNA Sequences Exceptions](RNA-Sequences-Exceptions) of this service and now that we have it finished it is time to talk and describe what is going to be the controller that is going to expose all the things by endpoints.

# Controller

This controller defines the endpoints that can be called through different http requests. These endpoints accept requests of different types, so we will now show the exposed endpoints grouped by type.

## Get

Get requests have no input parameters, they are requests that execute something on the service server and wait for a response which will always have an http code and may sometimes contain an object.

### Help

This endpoint is to get information about how to use the service.
```
Request
endpoint: ./rnaSequences
```
It must be return the help about how to use the service.
```
Response
{
  Status Code: 200 OK
  Body: {
    Text with the help info.
  }
}
```
_To find more information about how it works you can see it in the [RNA Sequences Service: Get Help](RNA-Sequences-Service#get-help)_.

### Next Gen

This endpoint is to get the next gene found on the file selected.
```
Request
endpoint: ./rnaSequences
```
It must be return the next gene found in the file selected by the endpoint [_"Post Select File"_](#Post-Select-File).
```
Response
{
  Status Code: 200 OK
  Body: {
    {
      "gene": Gene, // With the gene found in the file or a empty Gene if there are no more genes.
      "next": true if the file is not read until the end and maybe are more genes.
    }
  }
}
```
_The object retuned is described in [RNA Sequences Model: Process RNA Sequence DTO](RNA-Sequences-Model#process-rna-sequence-dto)._

Also it can return exceptions:

* If it is called and before do not set the file to be analyzed using the endpoint [_"Post Select File"_](#Post-Select-File):
  ```
  Response Exception
  {
    Status Code: 400 Bad Request
    Body: {
      {
        "status": 400,
        "error": Text with the error message throw by the exception
      }
    }
  }
  ```
  _To learn more about that exception read the [RNA Sequences Exceptions: File Not Load](RNA-Sequences-Exceptions#file-not-load)._

* If it is called and something is wrong during the process of the mRNA Sequence:
  ```
  Response Exception
  {
    Status Code: 422 Unprocessable Entity
    Body: {
      {
        "status": 422,
        "error": Text with the error message throw by the exception
      }
    }
  }
  ```
  _To learn more about that exception read the [RNA Sequences Exceptions: RNA Sequence Data](RNA-Sequences-Exceptions#rna-sequence-data)._


_To find more information about how it works you can see it in the [RNA Sequences Service: Next Gen](RNA-Sequences-Service#next-gen)_.

## Post

### Select File

This endpoint is to select what is the file that is going to be analyzed. It needs the path of the file that must be located on the server machine and it can accept relative paths from the application folder where the application is running.
```
Request
endpoint: ./rnaSequences/selectFile
{
  body: {
    JSON {
      "rnafilepath": "$path"
    }
  }
}
```
It must be return that the file was set successfully and the ReadStream is created and ready to be invoke with the [_"Get Next Gen"_](#Get-Next-Gen) endpoint.
```
Response
{
  Status Code: 201 Created
}
```
If the file not exist it must be return an exception:
  ```
  Response Exception
  {
    Status Code: 404 Not Found
    Body: {
      {
        "status": 404,
        "error": Text with the error message throw by the exception
      }
    }
  }
  ```
  _To learn more about that exception read the [RNA Sequences Exceptions: File Not Found](RNA-Sequences-Exceptions#file-not-found)._

_To find more information about how it works you can see it in the [RNA Sequences Service: Select File](RNA-Sequences-Service#select-file)_.

# Continue reading the Story

Now that we have all defined, we can start whit the tests of the service. For these reason the story continues with the definition of the [RNA Sequences Unit Tests](RNA-Sequences-Unit-Tests).
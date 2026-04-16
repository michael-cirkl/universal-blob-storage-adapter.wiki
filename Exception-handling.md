The library emits two types of exceptions. `UbsaException` for errors related to storage, and `IllegalArgumentException` for basic validations (negative number of seconds etc.)

`UbsaException` is a replacement for `S3Exception`, `BlobStorageException` and `StorageException` from S3, Azure and GCP SDKs. Just like them, it contains a method to get the HTTP status code of the response. This is taken from the original exceptions from the SDK, but it can be null if the cause of the error is an IOException, where a status code is not available.

When using S3 or Azure Blob Storage, the library throws more specific exceptions, such as `BucketNotFoundException` or `AccessDeniedException`. These are subtypes of `UbsaException`, meaning that all storage exceptions will be caught, if you catch `UbsaException`. Google Cloud Storage SDK does not expose the cause of the error, so when using GCS SDK for the client, the library only throws `UbsaException`. 

This means that if you are migrating from S3/Azure to Google Cloud Storage, you will need to rewrite your exception handling to only catch `UbsaException`.
However, if you are for example currently using S3 and want to migrate to Azure, you can keep catching specific exceptions, and just rewrite them from specific S3 exceptions to specific Ubsa exceptions.

The library contains these specific exception types. Not all S3/Azure exception causes are covered, the ones without a mapping throw `UbsaException`. If you are interested to see which S3 and Azure Blob Storage exception causes map to these exception types, check `client.exception.types` package, or read it from a javadoc report, since this information is contained in javadoc comments.

* AccessDeniedException
* AuthenticationFailedException
* BlobNotFoundException
* BucketNotFoundException
* BucketAlreadyExistsException
* ConditionFailedException
* InvalidRequestException
* RequestTimeoutException
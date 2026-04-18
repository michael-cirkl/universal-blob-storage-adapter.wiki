This page describes how to use the UBSA library.

This shows a minimal example how to set up the library.
1. Download the UBSA library from Maven Central https://central.sonatype.com/artifact/io.github.michael-cirkl/ubsa/overview
1. Download a Java Blob Storage SDK, either for S3, Azure Blob Storage or Google Cloud Storage.
1. Configure a client from the installed SDK (`S3Client`, `S3AsyncClient`, `BlobServiceClient`, `BlobServiceAsyncClient`, `Storage`)

For example:
```java
S3Client s3 = S3Client.builder()
    .region(Region.US_EAST_1)
    .credentialsProvider(DefaultCredentialsProvider.create())
    .build();
```
4. Create a universal client from the library using the provided `BlobStorageClientFactory`. Example for S3:

```java
// Sync
BlobStorageSyncClient client = BlobStorageClientFactory.getSyncClient(s3);
// Async
BlobStorageAsyncClient client = BlobStorageClientFactory.getAsyncClient(s3);
```

5. Now you can call storage operations on your universal client.

```java
client.createBucket(...);
client.createBlob(...);
client.getBlob(...);
```

And that's it. You are welcome to build any abstractions on top of it, the library accepts any configured client, so if you are using Dependency Injection, S3 Quarkus extension or anything similar, that is supported too.

If you want async Google Cloud Storage Client, create `Storage` with `.grpc()` and pass it into `createAsyncClient()`.

A recommended way to use Ubsa for migrations is making a wrapper class with references to both the native client and the library client, and incrementally rewriting your application to use the library's client. This allows more careful testing and can avoid unforeseen issues.
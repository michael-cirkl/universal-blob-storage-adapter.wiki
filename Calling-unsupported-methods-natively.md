The library provides a synchronous and asynchronous unified client for accessing blob storage. However, it does not support all possible storage methods. The library allows you to unwrap a native configured client (`S3Client`, `BlobServiceClient`, `Storage` etc.) from the library's unified client, and use it to call a method that is only available on for example S3 SDK. 

```java
BlobStorageSyncClient client = ...
S3Client nativeClient = client.unwrap(S3Client.class);
nativeClient.createMultipartUpload(...);
```

While doing this in methods is possible, a more maintainable way to do this is to create a wrapper class, that holds references to both the clients, implements the interface and adds extra methods. For example:

```java
class ClientWrapper implements BlobStorageSyncClient {
   S3Client nativeClient;
   BlobStorageSyncClient client;

   @Override
   Boolean bucketExists(String bucketName) {
       return client.bucketExists(bucketName);
   }

   CreateMultipartUploadResponse createMultipartUpload(CreateMultipartUploadRequest request) {
      return nativeClient.createMultipartUpload(request);
   }

   .... other methods
}
```

This is an S3 example but it is possible with all 3 supported SDKs. With both sync and async. Since the library's client is created by passing the native SDK's client into BlobStorageClientFactory, unwrapping is not strictly necessary here, as you can just configure lets say S3Client, then pass it into `BlobStorageClientFactory.getSyncClient(nativeClient)`, which will return BlobStorageSyncClient.
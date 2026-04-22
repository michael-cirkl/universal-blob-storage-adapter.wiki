Universal Blob Storage Adapter (UBSA) is a universal object storage client that can access S3, Azure Blob Storage and Google Cloud Storage using a unified interface. It uses their Java SDKs under the hood, so configuration and behaviour is the same. UBSA has both an asynchronous and synchronous client. It is first, or one of the first libraries to ever make an async nonblocking universal client for blob storage.

UBSA keeps client configuration native, but storage operations and exception handling unified. And because it uses SDKs under the hood, it allows you to call methods that are outside the interface too, with the configuration of the client you provided. This again makes it the first solution of its kind to provide forward compatibility.

It is a wrapper around `S3Client`, `BlobServiceClient`, `Storage` etc. You call it via its unified interface, it then calls these SDK clients. Ubsa is a Java (JVM ecosystem) library and all that is needed to install it is to download it from Maven Central.

UBSA is a tool that can help when migrating Object Storage providers, or even just Object Storage SDKs with the same provider (GCP). You can incrementally rewrite your storage operations to use the UBSA client. When you are done, you switch the configuration provided to UBSA, and it will start using a new SDK under the hood.

Link to Maven Central: https://central.sonatype.com/artifact/io.github.michael-cirkl/ubsa/overview

Setup tutorial: [How to use UBSA](../How-to-use-UBSA)
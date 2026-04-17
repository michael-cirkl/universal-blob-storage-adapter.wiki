## Build

This section describes how to build and run tests, if you want to make changes to the library locally.

The library is a multi-module maven project. The code of the library is in the `blob-storage-adapter` module, and tests are in the `testing` module. This allows you to test the library with different version SDKs than it was built with, which is supported behaviour.

Building is quite simple, the library itself (blob-storage-adapter module) can be built with `maven package`

## Test
The library includes several integration tests and testing scenarios that cover basically all methods of the client interfaces. They are located in the `testing` module. The test environment is configured via a `.env` file you should place in the root of the main project. There is a `.env.example` file that shows possible configuration. The .env file is used to provide credentials that are going to be used by the SDKs when testing.

Azure Blob Storage and S3 have emulators of their blob storage which can be used for local testing. It is much faster compared to making network calls to real datacenters, and free, therefore it is recommended to use them. The `.env.example` file as is included in the repository already has the right credentials to connect and use these emulators. All you need is to launch them, which can be done via `docker-compose.yml` file in root of the project.

If you don't configure credentials for a particular SDK in the `.env` file, the tests for that SDK will be skipped. Google cloud does not have a working emulator, so if you copy the `.env.example` file to `.env` 1:1, it will launch S3 and Azure Blob Storage tests on emulators, and skip Google Cloud tests.

## Google Cloud setup
If you want to run even the Google Cloud tests, you need to create a Google Cloud account and run the tests on their public cloud infrastructure. They do have a 90-day limited free tier.

1. Setup Google Cloud account on https://console.cloud.google.com/
1. Create a project. Put the id of the project into the `.env` file as shown in the example
1. Create a service account (Service accounts tab under IAM & Admin)
1. Create a custom role (Roles tab accounts tab under IAM & Admin)
1. Give the role the following permissions:

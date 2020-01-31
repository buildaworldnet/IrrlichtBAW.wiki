# BaW File format philosophy

## Prologue

The file format consists of _Blobs_ which are binary dumps of C++ structs. These structs are carefully designed to ensure they have the same memory layout on all compilers available. The way to achieve that is to make sure there are no padding bytes. BaW format is able to load various version of BaW files with fixed size known as _fixedSizeBlob_ or with size that may be known only on runtime (like `ICPUBuffer`, you can't specify it's size while compiling) called `variableSizeBlob`. The writer is able to deal only with the latest version. It can serialize everything deriving from `BlobSerializable`, so all Assets available at the moment. BaW format has been also designed to deal with a data not being an Asset nor `BlobSerializable`, but data being raw.

## File

### Layout in general

The BaW file looks like bellow:

* Header
* Table of Offsets to Blobs
* Blob Headers
* Blob Data

Where Header looks like:

* 256bit header which consists of `HEADER_STRING` ("IrrlichtBaW BinaryFile") and the file version 
* Number of Blobs
* 128bit Initialization Vector used for block based encryption
* A fake-sized array of offsets for indexing Blobs

### Layout in memory

```
{FileHeaderVN}
{Table Of Offsets To Blob Contents}
{Blob Headers}
{Blob Contents}
```

Where `FileHeaderVN` is _sizeof(FileHeaderVN) - sizeof(uint32_t)_. The `sizeof(uint32_t)` is just a fake array mentioned above - for indexing Blobs. `VN` postfix means _version_. Blob Headers are separated with Blob Contents because Blob Contents may be compressed, or encrypted, so per-blob-header needs to be apart separately from the contents. It allows to  read headers without decryption or decompression. Significant thing to remember is read **offset in Table Of Offsets is relative to file position**.  

// TODO
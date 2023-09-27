# Welcome to the cipher-master wiki! In this, I've tried to create a compact and reliable solution to handle compress+decompress operations on any cipher of your choice.

## What all are algorithms supported?
*   LZMA
*   ZSTD
*   GZIP
*   LIMO_ZSTD
*   ZSTD_Proto
*   GZIP_Proto

## What are use-cases the solution plays a good role?
Any place where you want to compress data before storing in record-size constrained document DB (OR) decompress data for manipulating existing document.

## How does client interacts with solution?
Service for clients carried over API interaction between parties

## How's this solution stands out?
* Support available for multiple cipher algorithms
* Low latent(~1ms)
* High throughput achieved by introducing parallelism
* API Authentication available
* And what not to say YES😁 to use it

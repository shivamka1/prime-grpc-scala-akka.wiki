## Requirements
The requirement is to design and develop services that work in synergy using gRPC to stream a comma-separated sequence of prime numbers up to a given number (and including if a prime number itself) over RESTful endpoints.

## Design Proposal
We can write two services namely `prime-generator` and `prime-proxy`.

<p align="center">
  <img src="https://i.postimg.cc/TwJV6kX8/prime.png" />
</p>

[![prime.png](https://i.postimg.cc/TwJV6kX8/prime.png)](https://postimg.cc/MMXM0mTt)

## Project Layout
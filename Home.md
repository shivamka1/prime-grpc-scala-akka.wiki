## Requirements
The requirement is to design and develop services that work in synergy using gRPC to stream a comma-separated sequence of prime numbers up to a given number (and including if a prime number itself) over RESTful endpoints.

## Design Proposal
We can write two services namely `prime-generator` and `prime-proxy`. 

- `prime-generator` will be responsible for efficiently generating a sequence of prime numbers up until a given number and stream it to `prime-proxy` over gRPC when requested.

- `prime-proxy` can then stream these prime numbers as a comma-separated sequence of numbers over RESTful endpoints.

<br/>

[![prime.png](https://i.postimg.cc/TwJV6kX8/prime.png)](https://postimg.cc/MMXM0mTt)

<br/>

The RESTful endpoints could be made available for consumption behind a `reverse-proxy` server as shown in the diagram above. Since both the `prime-generator` and `prime-proxy` services are stateless we could scale these services hassle-free by spinning-up multiple container instances and have them load balanced behind a reverse proxy.

## Testing Services
See [README](https://github.com/iamsmkr/prime-grpc-scala-akka/blob/main/README.md) on how to run tests.

### Unit Testing
- #### Prime Generator
  Unit test cases are implemented for prime generator utility as property-based tests. The utility itself generates a continuous stream of prime numbers, the test suite however tests for validity of a the stream up until a given number only. For any number less than 2, an empty stream is tested to be expected.

- #### gRPC Service
  gRPC service implementation is property-based unit tested. For any number less than 2, `GrpcServiceException` is tested to be expected.

- #### RESTful Routes
  `prime-proxy` routes are unit tested using [Route Testkit](https://doc.akka.io/docs/akka-http/current/routing-dsl/testkit.html) to return valid responses. For any invalid endpoints reached, the services is tested to expect proper error messages to be presented to the user.

### Integration Testing

- #### End-to-end
  Simplest of all test suites, end-to-end integration tests attempt to make REST API calls to actual `proxy-server` instance and validates responses.

  **Note**: End-to-end integration testing requires both `prime-proxy` and `prime-generator` services to be up and running.


## Project Layout
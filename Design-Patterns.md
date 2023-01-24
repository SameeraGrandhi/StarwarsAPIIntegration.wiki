This page covers the usage of all the design patterns used in the code.

### Microservice design patterns

Retry & Circuit Breaker pattern

Used spring-retry framework for implementing this. Every time the swap api fails to respond, our system will initially try to retry first if the circuit is closed already. It retries exponentially and if the calls fail and breaches the circuit breaker threshold value, the circuit will be marked as open and code will not allow any other requests to the underlying service giving it some time to recover rather than bombard it with requests. So, whenever a user tries to make a request during this period of time, the request will be executed with a default/fallback method. Here the user will be receiving some hardcoded results rather than from the API server. To make this behaviour more seamless, there can live a sidecar in the docker container which will retrieve the resources values periodically and store them in a filesystem like s3. So when the fallback happens we rely on the filesystem data rather than the hardcoded values to be more appropriate to user.

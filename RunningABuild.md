Perhaps the most powerful use of the jenkins-rest is when the REST API
calls are combined to submit a job, track its progress and report on
the build status.

At a high level, the steps to submit a job and track it to its completion are:

1. Call the build API. This returns an `IntegerResponse` instance with the queue id number of the submitted job
1. Poll the queue API using the queue id. Polling returns a `QueueItem` instance which contains the state of the build in the queue. The state could be a:
    1. build cancellation before the build even starts (do not wait anymore)
    1. build pending (continue to wait or time out)
    1. build executing with a build number (move on to the next step)
1. Poll the buildInfo API using the QueueItem build number. This returns a `BuildInfo` instance. When the `buildInfo.result()` is no longer null, the build is done and the `result()` contains the build status (passed, failed, etc).

A complete example is available in [RunningABuild.groovy](RunningABuild.groovy).

To run the example, an live instance of Jenkins is required. To run the example:

```bash
JENKINS_REST_CREDENTIALS=user:password JENKINS_REST_ENDPOINT=http://localhost:8080/ groovy RunningABuild.groovy
```

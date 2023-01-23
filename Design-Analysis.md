Welcome to the StarwarsAPIIntegration wiki!

## Trade-Off's
Here we are going to discuss about the design trade offs that have been for this project:

### 1. Server:

The service is currently deployed in a docker container which is a long running server highly available. The reason for not going with serverless architecture is the type of functionality we are performing. Search involves heavy weigh operations internally at application which adds up to the cost of bootstrapping the serverless functions at runtime. Consider the fact of choosing AWS Lambda, the cold start issues added with Spring boot and Java bootstrap will be additional cost to the API latency. This impacts user experiences and reduces the performance of the application. So the choice of running long running container with auto scaling enabled can be a good fit for this application. Eg: AWS Fargate, ECS etc.

### 2. Choice of dependency injection framework:

We are going to deal with 3 in this section Spring, Guice, Dagger. Spring has been a leader in this ecosystem with wide range of implementations, features offered. This reduces the overhead of re-inventing the wheel of writing from scratch. So, spring can be a great fit for us. One of the disadvantage that comes with spring is that all the dependency injection happens at runtime during bootstrap and this can be a concern if are opting to deploy our service on a serverless framework while on other hand Dagger provides compile time injection reducing the bootstrap massively. 

### 3. Caching

For this application, as initial cut I have choosen an in-memory cache framework. With scale of application this will not work and will lead to incosistent data issues. We can go for distributed caches like redis at that point of time. For now, I have confined /limited to in-memory caching. There are wide number of caching frameworks in the java ecosystem like Google Guava, Ehcache, JCS. Ehcache on the other hand supports the JSR of the spring interface and provides seamless integration with minimal annotations. While Guava does not have JSR support, it can be tight coupling in terms of implementation. 

## 2. Deployment Improvements 
### Utilizing Docker multi-stage builds

Current pipeline has a separate stage which performs the build and then does a docker build on top of the artifact that is generated from the previous stage. This could eventually eat up space in the jenkins (or build) machine and also there is no source of track of isolation of the build , all the tools need to be present on the build machine. Eventually being dependent on the host machine. Instead, we could use docker multi stage builds, where the artifact will be generated from one of the stage and passed it next to build the image. This image can be tagged with build number and pushed to a container registry like ECR, dockerhub , GCR etc. The deploy stage would pull the in the image that is tagged with the build number and orchestrates the containers accordingly.

### Making fully CI/CD
Once a commit is merged/pushed into the repository, github generates events and these can be listened using the webhooks. The Jenkins pipeline can be triggered using this webhook. So whenever a code is merged into the pipeline, within few minutes all the changes will be deployed to production (adhering to all set of intermediate validations like code quality checks, integration tests, load testing) etc.



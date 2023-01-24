This page highlights what are the assumptions made and what improvements this integration can take on


### Assumptions

1. The details displayed are specific to that resource and did not nest within sub-resource

### Improvements
The below diagram illustrates how the current flow can be improvised to include few elements 
like authentication & authorization with AWS Cognito . Using AWS Fargate to deploy services
API Gateway helps to keep the load under control with rate limiting allowed.

![Improvementsto architecture](https://github.com/SameeraGrandhi/StarwarsAPIIntegration/blob/main/docs/images/improved-arch.png)

Resource reference: https://www.youtube.com/watch?v=3Pk4Cma04pU&ab_channel=ScalableScripts

### Deploying

1. Build image
  
   ```shell      
   $ docker build -t APP_NAME .
   ```
        
2. Log into AWS

   ```shell
   $ aws ecr get-login-password --region region | docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.region.amazonaws.com
   ```
        
3. Tag and push

   ```shell
   $ docker tag APP_NAME ACCOUNT_ID.dkr.ecr.region.amazonaws.com/APP_NAME:latest
   $ docker push ACCOUNT_ID.dkr.ecr.region.amazonaws.com/APP_NAME:latest
   ```
     
### After Deploy

The following steps don't actually change anything. Just create a new service with the same name. Take note that the `IP Address` changes every time you create a new service.

- Go to cluster and service.
- Select service and click update.
- Set the number of tasks as 0 and update.
- After deployment is finished, re-scale the number of tasks to 1.
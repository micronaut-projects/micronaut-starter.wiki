## Architecture

![Micronaut Launch Architecture](https://github.com/micronaut-projects/micronaut-starter/assets/864788/2a30056f-8a51-40e5-9893-30d539882705)


## Devops
The UI is built via [micronaut-starter-ui](https://github.com/micronaut-projects/micronaut-starter-ui). 

It uses a [configuration file to define the url where a version of `starter-server-netty` is deployed](https://github.com/micronaut-projects/micronaut-starter-ui/blob/master/app/launch/public/mn-version-feed.json). 


![Launch screenshot with URLs](https://github.com/micronaut-projects/micronaut-starter/assets/864788/a5e468ce-cc2d-4f1e-8b94-8c898eb705be). 

When you click the radio button of the release, the UI does a request against the URL to refresh its options (e.g. different JDKs). 


`starter-server-netty` is deployed to Cloud Run in GCP. Whenever, we release a version of starter a new cloud run instance is created with the version number. 

<img width="470" alt="Cloud Run version numbers" src="https://github.com/micronaut-projects/micronaut-starter/assets/864788/17029405-21b2-4015-9ce7-5f5cd26d802e">

When we do a release, we do two deployments 

```
gcloud beta run deploy micronaut-starter-latest 

gcloud beta run deploy "micronaut-starter-$version"
```

Cloud Run allows for a custom domain to be mapped to a particular version. 

We have the following mappings: 

![Cloud Run Mapping](https://github.com/micronaut-projects/micronaut-starter/assets/864788/8d3cfe97-cbf5-4305-9d41-89e56db7f03d)

When we a release a mayor version we should change the release workflow of the prior version to release to prev instead. 

```
gcloud beta run deploy micronaut-starter-prev
```

## Manual Mapping

![Manage Custom domains](https://github.com/micronaut-projects/micronaut-starter/assets/864788/651e6d25-b090-44d8-88ab-321595af0997)

![mapping selection](https://github.com/micronaut-projects/micronaut-starter/assets/864788/43494527-af19-4a11-8d69-4a99a3d16f31)

![Edit and Deploy new version](https://github.com/micronaut-projects/micronaut-starter/assets/864788/89c804c2-9900-4956-8b24-c3a4a250eb4c)

![Select Container Image URL](https://github.com/micronaut-projects/micronaut-starter/assets/864788/fe526aaf-4a77-49f8-b988-42297cf4ea49)


The UI is built via [micronaut-starter-ui](https://github.com/micronaut-projects/micronaut-starter-ui). 

It uses a [configuration file to define the url where a version of `starter-server-netty` is deployed](https://github.com/micronaut-projects/micronaut-starter-ui/blob/master/app/launch/public/mn-version-feed.json). 


![Launch screenshot with URLs](https://github.com/micronaut-projects/micronaut-starter/assets/864788/a5e468ce-cc2d-4f1e-8b94-8c898eb705be). 

When you click the radio button of the release, the UI does a request against the URL to refresh its options (e.g. different JDKs). 


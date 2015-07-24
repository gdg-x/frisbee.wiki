# Developer Documentation

## Build System
The project is using the gradle build system.

## Configuration
All secret API keys are stored in keys.xml

Furthermore, you need to use a debug.keystore for signing that is whitelisted for Google Plus Sign-in. 

###hub_client_id
the hub client it is used to get a scoped auth token. This token is send to the hub for GCM.
```
scope = "audience:server:client_id:" + BuildConfig.HUB_CLIENT_ID
```

## GDG-X Hub/Google Developers Groups API
Event data are received from [developers.google.com](https://developers.google.com/groups)

Tagged events are received from the [GDG-X Hub server](https://hub.gdgx.io/developers/api)

All api calls are wrapped in a [ApiRequest](https://github.com/gdg-x/frisbee/blob/master/app/src/main/java/org/gdg/frisbee/android/api/ApiRequest.java)
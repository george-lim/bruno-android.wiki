## Secrets
In order to run Bruno, you'll need to add API keys for Google Maps SDK and Spotify Auth to `secrets.properties`. Start by cloning `local.defaults.properties` to `secrets.properties` in the root directory. If you are not deploying, you do not need to modify the signing config options in `secrets.properties`.

### Signing config
Execute the following from the root directory and copy the respective values to `secrets.properties`:
```
UPLOAD_KEYSTORE_NAME=upload-keystore.jks
UPLOAD_KEYSTORE_PASSWORD=********
UPLOAD_KEY_ALIAS=androidreleasekey
UPLOAD_KEY_PASSWORD=$UPLOAD_KEYSTORE_PASSWORD

keytool -genkey -v -keystore $UPLOAD_KEYSTORE_NAME -storepass $UPLOAD_KEYSTORE_PASSWORD -alias $UPLOAD_KEY_ALIAS -keypass $UPLOAD_KEY_PASSWORD -keyalg RSA -keysize 2048 -validity 100000
```

### Google Maps SDK
1. [Create an API key for Google Maps SDK](https://developers.google.com/maps/documentation/android-sdk/start#get-key)
2. [Enable the Routes API](https://developers.google.com/maps/documentation/routes/get-api-key?setupProd=enable)
3. Replace `DEFAULT_MAPS_API_KEY` with your API key in `secrets.properties`

### Spotify Auth
1. Run the Gradle task `android/signingReport` to get the SHA1 fingerprints for debug and release
2. [Create a new Spotify application](https://developer.spotify.com/dashboard/create)
3. Ensure that `bruno://callback` is used as the redirect URI
4. Ensure that `com.bruno.android` package is added with both SHA1 fingerprints
5. Copy the client ID and client secret values to `secrets.properties`
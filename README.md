# Android basemap starter for a feature-layer exercise

The current Java example opens an OpenStreetMap basemap over Kenya. Feature-layer loading is the intended next exercise. The checked-in activity covers the basemap stage only.

## What to inspect

- [MainActivity.java](app/src/main/java/com/wencetechnologies/wsimiyu/wencefeatureserviceapp/MainActivity.java) creates the map, sets the initial viewpoint and handles the map view lifecycle.
- [The layout](app/src/main/res/layout/activity_main.xml) contains the map view.
- [The build configuration](app/build.gradle) records the original ArcGIS Runtime SDK for Android 100.8.0 dependency, compile SDK 29 and minimum SDK 21.

## A follow-on exercise

Starting from the basemap, load a public feature layer and check that its features are visible at the chosen extent. For a new Kotlin implementation, Esri's [ArcGIS Maps SDK for Kotlin tutorials](https://developers.arcgis.com/kotlin/tutorials/) include an **Add a feature layer** walkthrough.

This is an early Android project. Compatibility with current Android Studio releases is unverified.

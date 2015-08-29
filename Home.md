Welcome to the GeoLocalizationService wiki!

# Description
This project is a webservice developed with WCF to expose rest services for geolocalization. The project is part of a small software which is also composed by a Google Maps user interface used to test this webservice. The code of the user interface can be downloaded [here](https://github.com/fran9rodriguez/GoogleMapsUI).

# Architecture
The WebService is composed by 4 parts. The Webservice interface (GeoLocalizationWS), a Business Layer (GeolocalizationBL), a Data Layer (GeoLocalizationDL) and a Cross Layer (GeoLocalizationCL). This Last Layer is used to connect with external services such as Loggly.com to register the exceptions and traces and to define the cross objects to use in the application. Finally, the project also contains an extract project for unit tests called GeolocalizaionUT




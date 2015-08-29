Welcome to the GeoLocalizationService wiki!

# Description
This project is a webservice developed with WCF to expose rest services for geolocalization. The project is part of a small software which is also composed by a Google Maps user interface used to test this webservice. The code of the user interface can be downloaded [here](https://github.com/fran9rodriguez/GoogleMapsUI).

# Architecture
The WebService is composed by 4 parts. The Webservice interface (GeoLocalizationWS), a Business Layer (GeolocalizationBL), a Data Layer (GeoLocalizationDL) and a Cross Layer (GeoLocalizationCL). This Last Layer is used to connect with external services such as Loggly.com to register the exceptions and traces and to define the cross objects to use in the application. Finally, the project also contains an extract project for unit tests called GeolocalizaionUT

# Services
## SearchResults GetLocations(string Latitude, string Longitude, string maxDistance, string maxResults)
### Description
This service provides a json object with the results of a search of Locations. This search is carried out around a location (defined by Latitude and Longitude) in an area with a distance "maxDistance". The number of rows in the answer will be limited by "maxResults".

The service grab the data from an Excel file with CSV format which contains Locations information (address, latitude, longitude). The Data Layer implement an ExcelDL class to extract the data, but in case that you want to change the data source, you only need to do the following:

1. Change the key <add key="dataSource" value="CSV" /> web.config for a new value. for instance SQL
2. Implement the new class in the Data Layer which should inherit from IDataSource 
3. Update the method that you need in GeoData class

In order to decide which is the best way to grab a huge amount of rows from the excel file I've develop different methods with different approaches, and after comparison, I think the best way is to read the file with StreamReader and using Parallel Loop. The approaches have been the following:

1. getAllLocationsFileReaderLinq
2. getAllLocationsStream
3. getAllLocationsStreamParallel
4. GetLocationsLinqToExcel
5. GetLocationsOldbConnection
6. Async approach

After get the data, the business layer method "GeoQuerys.GetLocations" sort the list of locations and limit it to the max number of results using LINQ querys.

### Optimization
After several test for files of more than 1.000.000 the records the time for answer is about 2 seconds. This delay is due to the time needed to load the excel file, for this reason i've explored different optimization alternatives.

1. Cache
2. Async tasks.

### Testing

1. [Dowload the code](https://github.com/fran9rodriguez/GeoLocalizationService)
2. go to SearchService.svc in GeolocalizationWS
3. Compile and F5
4. http://localhost:63577/SearchService.svc/GetLocations/52.357596/4.916209/1000/100


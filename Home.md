# Documentation of the IoT Use Case 

“Calculating the shortest waiting line and distance for a local chain.”

A group project created by Viktoria Bub, Cindy Schröder, Jin Su, Robert St Germain, Taufiq Sabuwala and Oliver Brown

## Introduction

We are trying to determine the optimal subsection of time to acquire a hot caffeinated beverage from a local chain. In other words, we are developing a system that can help people find the shortest wait time to get a Tim Hortons coffee in their hand. 

We are receiving data from each shop on how many phones can be detected in line and thus the average wait time. Combining that with the user’s location we can locate the optimal location to get a coffee the fastest.

Our application offers Tim Hortons a sufficient way to improve their customer satisfaction. By integrating our application into their Tim Hortons app, every customer can check in the app for the shortest wait time to his/her coffee. No complaints over long waiting queues anymore. 

## Business Case

The Canadian students enjoy their coffee very much, and the limited time between classes often mean they are unable to get one without risking being late for their next lecture. This project will help those students by seeing which of the Tim Hortons near them has the shortest wait time and minimize the risk of missing the start of class.

This service will likely be found useful by many businesses to help improve customer satisfaction, which will be elaborated further when scope is discussed.  

## Scope

The service will, at the time of release of the application, be available effectively for the area of Oshawa. While it is possible to start routing from any location on the American continent, only the Tim Hortons locations within Oshawa are accounted for, which results in a loss of effectiveness for the application when used outside of Oshawa. The Tim Hortons locations will not be dynamically acquired at the time of release and additional locations will have to be added manually by the developers, until a dynamic acquisition of Tim Hortons locations has been successfully implemented. In this regard it is also possible to extend the service to other types of establishments other than Tim Hortons and even incorporate different kinds of services altogether.

## The Steps to Reproduce the Demo

A list of the Tim Hortons in Oshawa is loaded into the program, providing the coordinates of each location in the form of latitude and longitude.

The main output of this program is the Tim Hortons’ location which requires the shortest total time for the user to place an order. This total time is calculated by combining the travel time from the user’s location to the Tim Hortons and the time it takes for the user to wait in the queue before they can place an order at the counter.
 
### Travel Time Calculation:
The program then obtains the user location information from the Leaflet UI, and determines the best route from the user’s location to each of the Tim Hortons using the Graphhopper API. The best route contains information such as total distance of the route and the time required to traverse the route. For this specific application the vehicle type “on foot” was selected as it best describes the user case and target demographics of the product.

### Wait Time Estimation:
For the purpose of this demo, the wait time estimation was simulated from traffic data in an attempt to mimic customer flow. For start, the traffic data is obtained from openstreetmap.org as an XML file, limited to the Oshawa region. The data is then fed into Kafka, and only selected information is extracted, i.e. positions (in latitude and longitude) of the cars, etc.
The cartesian product of the positions of the cars and the Tim Horton locations is map reduced by the key “Tim Hortons”, determining how many vehicles are within a certain radius of each Tim Hortons, and Every vehicle represents a customer which takes 60 seconds each to complete their order.
 
The calculated shortest total time to order will then be output to the Leaflet UI and be shown next to their corresponding Tim Hortons markers, which allows the user to make an informed choice in which Tim Hortons they should attempt to order from.

### Configuration Data

To access the webpage we used the URL <http://localhost:4567/index.html>.

## Using Leaflet within a web-application

To visualize the shortest time to acquire one's coffee it was decided to use Leaflet, an open-source JavaScript Library for interactive maps. Leaflet was supposed to give our IoT application an easy to understand and simple to use interface with which to operate the application intuitively. To achieve maximum simplicity and avoid code clutter we created a simple map-layer with a focus on Oshawa and placed a movable map marker on a fixed point within the visible map. 

The user can then drag-and-drop this marker to a desired location on the map. After dropping the marker on the map an event is triggered, which provides the java application behind the website with the necessary latitude and longitude data to start calculating the nearest Tim Horton’s and cumulating the travel time with the approximate waiting time to determine the shortest overall time to be served at a Tim Horton’s establishment. 

## Acknowledgment

We would like to thank Prof. Dr.-Ing. habil. Pfisterer for his tireless efforts to help us build this application. They are greatly appreciated and we could not have succeeded without them.

We would also like to thank Prof. Dr.-Ing. Martin for organizing this program and making this cooperative project possible.

## License


Copyright 2017 Jin Su

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.


***


<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.


## Video
Place link to video here when finished

## References
* <http://leafletjs.com/>
* <https://www.graphhopper.com/>

*Welcome to the Wind wiki!

## Background<br></br>
Wind is a data visualization that shows the speed of the wind at a given location over time in a line graph.  For instance, the application will show the speed of the wind, in miles per hour, at Fort Point, San Francisco from 9am to 6pm.  The data will be displayed on a two dimensional graph, the Y-axis denoting the speed of the wind, and the X-axis showing the time of day.

Immediately to the left of the wind graph is a data manipulation console.  Using toggles and other interactive features, the user can manipulate the shown in the graph.  For instance, the user can show up to five days worth of data; that is, the graph will render 5 separate lines showing the windspeed at a given location from 9am to 6pm.

The user can manipulate the data in other ways, as outlined below in the Functionality & MVP.

## Functionality & MVP
* Wind is a single page app.
* Windspeed for Fort Point, San Francisco renders as a line graph, Y-axis denoting speed in miles per hour and X-axis denoting time for the default time period, which is same day from 9am to 6pm.
* A console allowing for data manipulation is adjacent to the line graph.
* Users can select another day, other than the default which is today.
* Users can display up to 5 days worth of data on the graph.

In addition, this project will include:

*  An About modal describing the background of the visualization
*  A production README

## Wireframe
![image](https://sk-github-screenshots.s3-us-west-1.amazonaws.com/wireFrame.png)
## Architecture and Technologies
This project will be implemented with the following technologies:

* JavaScript for data retrieval, normalization and storage
* D3 for effects rendering
* And Browserify to bundle js files

In addition to the entry file, there will be three scripts involved in this project:

* wind.js: this script will handle the logic for issuing an API call to retrieve the data, normalize the data.
* rendering.js: this script will handle the logic of rendering the data using a D3 library.
* console.js: this script will handle the user input and resulting manipulation of the data.

## Implementation Timeline<br></br>
__Day 1__: Setup all necessary Node modules, including getting webpack up and running and D3 installed. Write a basic entry file and work on understanding the API.  Write a script, wind.js, to make an API call, retrieve the necessary data, and store in an object of use.
<br></br>
__Day 2__: Spend the day learning the D3 library and my particular application of that library.
<br></br>
__Day 3__: Integrate D3 library in rendering.js.  Produce a single graph with a single line.
<br></br>
__Day 4__: Construct console.js.  Produce a single graph with a single line.
<br></br>
__Day 5__: Flex Day.  Produce a single graph with a single line.

## Bonus Features<br></br>
There are many directions in which the Wind App could go.  Some of these directions include:
* Allowing the user to select from a variety of locations
* Animation: user inputs start and end dates, and the line graph shows a representation for each day, animating between each day.



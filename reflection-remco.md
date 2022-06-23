# Reflection Remco

## Expectations

So when signing up for the filter bubble machine project. My first expectations were that it was going to be a seriously complex issue with a lot of maths involved. Because it is still an ongoing research project from *Marcio Fuckner* and *Yuri Westplat*, I had the expectation that we wouldn't have all the resources available to work with. However, after the first meeting with *Marcio* and *Yuri*, I had a clearer idea of how the project was going to go.

Besides the expectations of the filter bubble project, it is also our final test of the Web Design and Development minor. Of course, that also comes with different expectations. During the 4-5 month period we learned a lot about different browser technologies, real time web, accessibility, progressive web apps and also more in depth diving of client side JavaScript. My expectations for implementing what technologies to choose and what to sideline, were that browser technologies would be on a lower priority because the end-users are going to be experts visiting the site on a desktop for research. We were noted that the client would like the implementation of websockets, so real time web would be more prevalent. I also expected not to really use the course WAFS (Web Apps From Scratch) because it is mostly client side JavaScript and that would influence how much the end-user has to download to access the application.         

## Reality

So after the 5 weeks of development, let's look at the expectations and their reality. So of all the 6 subjects we followed during the minor. I used web apps from scratch the most, our project is mostly based on client side JavaScript. Mostly because we used the D3 library and after my first code review with Robert there was no need for a backend. My expectation was that it wouldn't be preferable to load large amounts of JavaScript client side and even though D3 is a very lightweight library the visualization did get slower because of the large amount of data.

This might have been solved by using websockets, which was something the client desired. However, the way the data we received from the socket connection and the way the API delivered the data, even a lecturer told us that it was a really difficult way to implement the data into D3. In hindsight, we should have put more time into getting the websockets to work with D3 and deliver more concise feedback to Marcio the person responsible for the API and the websocket. 

## In the future…
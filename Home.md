# This page is a followup intreview after finishing the two week sprint to complete the back end of the project.

* ### Was there something that you really struggled with and had to come up with a creative solution for?
Error handling. Getting all the error messages to show up at the same time got really tricky depending on the situation. I used three diffrent methods for it depending on what the situation asked for. If I had to do it again I would commit to one method before starting so my code would have uniformity, making debuging easier and reducing mental load.

* ### Is there any code logic or syntax that you're proud of? Is there any code that works but you think could use improvement? Explain why.
`    const theEvent = await Event.findOne(
        {
            where:{id:eventId},
            include:[
                {model:Group,attributes:['id','name','private','city','state']},
                {model:Venue, attributes:['id','address','city','state','lat', 'lng']},
                {model:Image, as: 'EventImages',attributes:['id','url','preview']}
            ]
        })`
I learned that when I make a call to my database I can grab from more than one table WHILE also grabbing excatly the data I want. Preventing me from having to shape the data after the call.

* ### Is there any section of code that you think is particularly clean/maintainable?
No, It is a total hot mess. This project is the largest and most difficult thing I have created at the time of writing this. I had to tacke it head on, attacking any way I could. It did highlight the need for writing my code in a clean and consistant maner, which is for sure something I am bringing with me into my next project.

* ### Was there anything you did to make the code DRYer? 
No, but I added the authorization at the end after I had written all the routes that needed it. I absoultely should have made a helper function that takes a userId and a title then returns true or false. That would have saved me a lot of time and headache debuging permissions.

* ### What did you struggle with most during the project (time management, querying, etc.)? What lessons will you carry with you to your next project to reduce that struggle?
Time management was rough because the project was easily a 50 - 60 hour investment, and I did not realize that at the start. I also had a heavy work schedule these two weeks, so making the time to work on the project was rough. I ended up having to backload my hours into a couple marathon sessions followed by short sprints. Im taking two days off work for the next project.

* ### What did you learn about yourself as a solo programmer?
This project was a real confidance booster. I was really supprised at the speed of my debugging and problem solving skills. I would repeatedly find myself in a situation that needed a creative solution; then three to four times in a row write something that would throw an error. I would look at it and say, oh of course. At the end I would have a solution and realize I blew through a bunch of errors without getting stuck. I was a good feeling.

* ### Were there any tools that you used improve your workflow?
Good ol'fashioned people skills. Networking with my peers was huge. We were always working on diffrent things at diffrent times, but talking about the project ment when I got stumped I could ask someone if they ran into a similar issue, and how they handled it. Colaborative problem solving increased understanding, and reduced downtime.

* ### Is there something you would have done differently if you were to do it over again?
I would make a flow chart for my logic so my code had a uniform flow to it.

* ### Was there a moment that you wanted to give up, but you pushed through? How did you keep yourself going?
Of course there was. You cant sprint in a marathon without extreeme pain. There were moments where I was burnt out, and the finish line was still miles away. But there is no victory without action, sometimes you just need to keep acting untill you win.

* ### Is there something that you're excited about working on more in the future?
Im excited to put the front end together for this so I have an entire full stack project. Not just snipits of code, but a full manifested project to show off.

* ### What did you learn about backend development?
The schema visualizer is so much more important than I thought. I thought it was going to help me create my database then I would be done with it. But I reffered back to it many times while writing my routes.

* ### What parts of backend development are a good fit with your interests and goals? What parts are not?
I forsee most of my personal projects requiring backend development.

* ### If you were given a similar project to do now, do you think you could do it independently without an instructor? If not, how can you approach the next project with that in mind as one of your project completion goals?
I believe so. My ealier question required understanding of how everything works together, which I have now. My latter questions were about clairification on test specs.

* ### Is there any advice you could give to another developer looking to do the same thing as you?
Try to have an orderd flow to the section of code you write. If you need to logic something out do it the same way everywhere, it will make debuging much faster since you wont have to read every line every time.



Playing with Time

SPOILER WARNINGS: I’m a very visual practical learner, expect lots of images.

You may also see me use ‘p’ in screenshots to get visibility.

Tuesday morning of the second week I tackled a few tickets solo. 

The first ticket I focused on (and the topic of this blog) was/ is:
Posts show the date they were posted, and who posted [MEDIUM] 

![](https://i.imgur.com/BKCDVce.png)
Specifically the ‘It should be easy to see the date and time a post was made’ part.

So how did I get started? Previously Makers had provided us with a method that shows when a post was created and a team member had already done some work on this and managed to turn this...

![](https://i.imgur.com/WggpzA0.png)

![](https://i.imgur.com/sAgSkTv.png)

Into this.


![Please ignore the '.class' method here](https://i.imgur.com/Q7l22kK.png)

![](https://i.imgur.com/txbZ2Or.png)

[Read more about the .strftime method and it’s strange looking arguments here](https://www.shortcutfoo.com/app/dojos/ruby-date-format-strftime/cheatsheet)

Looks good but the test was failing....

![](https://i.imgur.com/b4py2jr.png)

And that’s when I got my hands on the code.

(At this point I played around in the html and rspec file trying different things but I didn’t have a full understanding of how this ‘created_at’ method worked and It's was first time I encountered the Time class in ruby)

Extracting the important info we can see that rspec... 
Expected to find: "July 09 2020 9:02pm"
But got: July 09 2020 8:02pm

The most important failing of this test was that it was an hour out. Why is that? And why are we testing ‘Time.now’ not ‘post.created_at’? 

‘post.created_at’ gave us what looks like time and date and ‘UTC’ what even is that? 

Lets’s find out…

![](https://i.imgur.com/Qg6TQPM.png)
‘ActiveSupport : : TimeWithZone’

Okay, can I add time to this? A quick google
https://stackoverflow.com/questions/6936203/how-to-add-minutes-to-a-time-object

![](https://i.imgur.com/0TcxZNa.png)
![](https://i.imgur.com/k1e2uC3.png)
Cool

I whipped out a text editor and started messing around.

![](https://i.imgur.com/NcjrbPV.png)

Now I know what strftime does. Formats this Time class and gives us back a string.

What about adding time to this? 

![](https://i.imgur.com/fHWLmfy.png)

If you remember ‘created_at’ gives us back something that looks pretty similar to ‘Time.now’

‘Fri, 10 Jul 2020 08:08:34 UTC +00:00’

What’s that UTC? Quick google

![](https://i.imgur.com/R7sypgv.png)

Nice, so it’s a time zone an hour behind where we currently are. 

So our test is failing because UTC time and the current time are not the same. Cool,

Let's try to subtract an hour from our test time. 

![](https://i.imgur.com/pnMdboS.png)

There we go, could look a little neater though. Important to note I could have also used ‘(Time.now - 3600)’ referring to the amount of seconds in an hour.

![](https://i.imgur.com/3VPvqXm.png)

Perfect! Or is it.

Turns out we didn’t need to manually subtract an hour from ‘Time.now’ to get this test to work. 

![](https://i.imgur.com/AsnoYxR.png)

There's a method for ‘Time’ that will do the same thing ‘.utc’

![](https://i.imgur.com/Ty66Tba.png)

However knowing how to subtract time like this is not a waste of time and you may see in a later wiki/ blog post covering ‘update their own posts for a maximum of 10 mins after they're created’ of the CRUD ticket.  

Our problem now is that the time displayed on our website is still an hour out. 

Let’s change the source and test to reflect this. 

![](https://i.imgur.com/8WDS0ds.png)

![](https://i.imgur.com/RriI7Ov.png)

And on our site it looks like this: 

![](https://i.imgur.com/cI9WOTg.png)

Cool. 

To wrap up in short, google everything, play, spike and get creative. 


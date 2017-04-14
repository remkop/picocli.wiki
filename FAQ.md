# Fearfully Anticipated Questions

### What's the big deal about the single source file?
How often have you chosen to write code to parse command line arguments 
yourself instead of using a library because you didn't want to burden your users with the extra dependency? 
 
It won't make your users happy when they get a command line application and in order to run it they need to download and specify another library, especially when the _only_ purpose of this library is to make life easier for the application author. It tells the end user that the author chose to make them do more work so that the author could do less work. Not nice. 

This is one way to solve that problem. It is easy to understand, easy to do, and it doesn't require any special tooling. 

### What's wrong with shading jars?
That is another way to solve the problem. It requires some tooling, but it can certainly work. 
You have somewhat less visibility on what actually goes into the uberjar, and 
there are some times when shading can cause issues, but that's usually when many libraries are combined.

Including the source is simpler. 

### That's a pretty big source file. Is that maintainable?
Good point. There is always a trade-off. In this case, the trade-off is that it makes my work as a maintainer slightly harder, but makes things easier for the end user. That's a good trade-off in my book. 

Under the hood there are actually quite a few inner classes and interfaces, so it's not as bad as you would think. The IDE does a good job here. We'll see if it becomes a problem down the road, but if it does, it'll be my problem and not the end user's. 

### How does picocli compare to JCommander and Args4j?

### How does picocli compare to other commandline parsers?

### Aren't you just reinventing the wheel?
Yes. 

![](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAARIAAAAJDRlMzk3Y2Y0LWQ0OTktNDU1Yi05MDk0LTJiYTVhODE0ODZjNA.jpg)

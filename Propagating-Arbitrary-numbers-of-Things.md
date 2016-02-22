# The Problem:
Lets say your client wants a blog or a image gallery, but you they don't know how many images or blog posts they're going to have. Presumably, after using the site for a few years, they'd have hundreds. How do you build a site that can handle that arbitrary number without you personally having to go back and update it every week?

#Some Assumptions:
For this tutorial, it is assumed you have an intermediate knowledge of HTML and CSS as well as a beginning knowledge of javascript and jQuery.

# The answer:
You've got to build the site in such a way that it propagates any number of these nearly identical elements on demand. You've got to build it so that you can pull the unique information from another source and plug it into a repeating structure that you inject into your HTML. Scared yet? don't be! lets get into it! 

# How:
##Step 1: Build your repeatable element.
The first thing you'll need to do is build a repeatable element in html and css. Be it a special kind of image or a blog post with time stamp, be sure to get this one element as close to PERFECT as you can, since you'll be duplicating it hundreds of times. When you build it, leave space for whatever unique information you'll plug in later. 

- Use a <div> around the entire thing you're making. This'll help you manhandle it around a page.
- Try to keep it short. You'll be re-writing it a few times so its nice if it isn't 10 elements large. 
- This is CRITICAL: you MUST leave placeholders for the unique information you'll plug in later. 

Ex: This is an example of a 'flipper', of which a client apparently wants an indeterminate number. Note how I've left a placeholder variable inside the <i> element called "CURRCON". This will be replaced later with a javascript variable representing my unique information.

    <span class='flipper'>
      <span class='card'><i class='fa CURRCON fa-4x'></i>
      </span>
    </span>

##Step 2: Build your containing element
This is simple, you just need a place which can hold all the things you'll be propagating. A simple < div > in your HTML like this: 

    <div class="FlipContainer">
    </div>

Will work just fine. Important to note: don't put anything inside the < div >. We're going to let the javascript do that for us. sometimes, I like to put a comment inside the div like "<!--Javascript fills this out-->" just to remind myself that its supposed to be empty and so I don't get nervous that there's nothing in there.

##Step 3: Get your unique stuff into arrays in JS:
To propagate unique information to each of your repeatable elements you'll need some way to reference each piece. To do this, I like to use arrays. this step really depends on what kind of information you're propagating but however you do it, get the information into an array, with each cell in the array representing one portion of information. Some ideas: 

- Get the user input from a separate form you've created and store it in the array
- For repeatable elements that require more than one unique piece of information (for instance a blog post with a body of text AND an author) you can use multidimensional arrays.

##Step 4: Iterate!
Now it all comes together! Use a for loop to iterate and print out as many of the repeatable element you need to fit all your unique content. The way to do this is to use the length of your unique information array that we made in step 3 to control how many times the for loop runs. Inside the for loop, inject your Repeatable element into your container element with the .append() function. Here's an example:

    for(var counter = 0; counter <= UniqueInfo.length; counter++)
    {
       $(".FlipContainer").append("<span class='flipper'>
      <span class='card'><i class='fa" + uniqueInfo[counter] + "fa-4x'></i>
      </span>
      </span>")
    }
   
so, examining the above code, we can see that the for loop will run as many times as there are items in the UniqueInfo array. Inside the for loop, we add the HTML for our repeatable element into our container element (FlipContainer, which we grabbed using JQuery). We did this with the jQuery function .append() but there are other ways, such as .text() and .html(). The critical trick here is that inside our repeatable element, we REPLACE the placeholder word from step 1 with information from our UniqueInfo array. This makes each of the repeatable elements have unique content that you didn't have to sit and write into the HTML by hand. 

The nice thing is, this method works for 10 unique elements or 10,000 unique elements. Can you imagine writing out 10,000 blog posts by hand? I can't. And now you don't have to either! This method is far superior. 
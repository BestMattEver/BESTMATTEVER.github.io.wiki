#The problem:
Date formats are a pain. Just... seriously, why do we have so many? And even the ones we agree upon are unwieldily and annoying to use. Wouldn't it be nice if we could get each portion of date information (year, month, day) into its own small, comparable unit?

#The Anwser:
We're going to use the generally agreed upon ISO-8601 date format, and break it down into its constituent parts and put each of those parts into an array. Then, using two such arrays we can compare the dates much more easily. I've written a cute little function to do just that, and I'll walk you through how it works.

Why use ISO-8601? There are a few reasons:<br>
1. Javascript has a built in function that turns a javascript Date() into this format: .toJSON().<br> 
2. It's human readable, but also compact and machine parse-able (which is what we'll be doing)<br>
3. Its a well established format that's been around for over 15 years.<br>
4. XKCD thinks it's a good format. you wouldn't argue with XKCD would you?<br>
![](http://imgs.xkcd.com/comics/iso_8601.png)

#How:
##Step 1: Get your date into the ISO-8601 format.
for reference, this date format looks like this:<br> 
      2012-04-23T18:25:43.511Z<br>
broken down a little further, you can think of it like this:<br>
      YYYY-MM-DDTHH:MM:SS.mssZ<br>
Getting your date into this format is easier said than done, but luckily as I mentioned above, if you're getting dates from javascript using the Date() object constructor, it's really easy. All you do is add .toJason() to the end of your declaration, like so:

    var myISOdate = new Date().toJSON();

That's probably the easiest way to get your date into the format we need, but there are most certainly others, especially if you're getting dates from some strange API that has no regard to conformity. godspeed. 

##Step 2: Use this function to turn your ISO-8601 date into an array!
I made this cool function that can turn ISO-8601 dates into an array with each portion of the date in its own cell in the array. here it is:

    function convertToTimeArray(dateTime)  
    {
      var dateTimeArray = [];
      dateTimeArray.push(dateTime.substr(0, 4));  //[0] year
      dateTimeArray.push(dateTime.substr(5, 2));  //[1] month
      dateTimeArray.push(dateTime.substr(8, 2));  //[2] day
      dateTimeArray.push(dateTime.substr(11, 2));  //[3] hour
      dateTimeArray.push(dateTime.substr(14, 2));  //[4] minute
      dateTimeArray.push(dateTime.substr(17, 2));  //[5] second
      return dateTimeArray;
    };

Essentially, this function takes an ISO-8601 date and since we know the years and hours and days and seconds are always going to be in the same place (assuming we have the same format given to us every time) this function goes through and cuts out each portion of the information contained in the string 'dateTime' (which is the ISO-8601 date we give the function.) The function uses the string method Substr() to get a sub-string of the string that is our date. It then uses the array function .push() to mash the substring we captured into an array, which it then returns. call this function like so:

    var myDateArray = convertTimeToArray(myISODate);

now, MyDateArray will contain years, months, days, hours, minutes, and seconds each in its own cell (for reference, I've written in comments next to each line in the function which piece of information it's grabbing and where in the array it'll be stored.) So, if you wanted to access the year of your date, you'd just write:

    myDateArray[0];

And for months, you'd write:

    myDateArray[1]

And so on, and so forth. neat, huh?

##Step 3: COMPARE!
Now, comparing specific elements of a date becomes really simple. For instance, if you wanted to know which of two dates has an anniversary earlier in the year, you'd just compare the months with a simple if statement like this:

    if(myDateArrayA[1] > myDateArrayB[1])
     {
       console.log("Date B is earlier in the year");
     }
    else
     {
       console.log("Date A is earlier in the year");
     }

Can you think of any other ways to compare these two arrays that might be useful?
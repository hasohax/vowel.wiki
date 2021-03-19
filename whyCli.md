# Why Command line
Discovery of ink changed the world. As a writer, pen and paper still continue to be the most accessible tools for writing but the world never stopped. We got the typewriter, the sound of clicks and rolling blade became a new craze. Yes, people did carry their type writers with them. Some times to the beach :-) . Computer was still a difficult to wrap your mind around, till we got the shining beautiful graphical interface riding on the new device - the MOUSE. The new user interface offers great comfort. We can write, research, proof, edit and finally publish from one single device that is both beautiful and portable; but we all know we seek more ..

## Less is More
True to the word - command line offers lot more than the graphical user interface. Let's say you have a file with two hundred contacts and you want to pull out the email addresses from number of fields and put it into a new file. You will probably need to leave your MS Word , pull the csv file in a spreadsheet, copy the email column into another spreadsheet and save back as a comma delimited csv. Fair enough. It will work if all the email addresses were in one field and even then it is a lot of work. All this can be done with just one command

`grep -o '[[:alnum:]+\.\_\-]*@[[:alnum:]+\.\_\-]*' EMAIL_SAMPLES.TXT | sort | uniq -i`

Reference - https://rietta.com/blog/grep-extract-e-mail-addresses-from-a-text-file/

## Information is cheap
Continuing with the example above, one can argue as to who understands this command. Frankly speaking , I don't and neither do I need to. All you need to do is search google (prefer duck duck) once and then this command is in the memory of your shell. You can store your command history as much as you want and. I have my bash history set to ten thousand. When Steve Jobs ( and or Bill Gates) forced the world into GUIs , the information was hard to come by. The manuals were bad if they were 'at all' there. There was no internet. Now you can search across the thousands of pr-installed manuals and endless help on internet with simple tools on command line.

## More is less
Again with the same example , think for a minute how would you provision such a command in a Graphical User Interface - you can't. With every new , so called "user friendly" layer , the designer of the UI sacrifices a multitude of options. GUI is less CLI . Touch interface is less than GUI. Audio interface is even lesser. You get the point - more comfort means less flexibility and even so called "comfort" is a misnomer because you need to drag your mouse to click tens of buttons and then find your way through hundreds of click baits advertisements. .

## Time has come
There was a time when when there used to one desktop in a home ; that too was a luxury. So desktop had to be a general purpose machine. It was as much a coding device for mom  as much a game buddy for the kid. Those days are gone. We have echoShow now for content consumption , smart phones to bank and pay the bills. So what is the point of desktop ? Fair point - Desktop is NOT for everyone. But if you really want to get some serious work done, command line environment on a big desktop is your friend - be it a long document , spread sheet , long emails , social media - everything is available on command line. The missing piece is little bit of patience in learning few core concepts and commands.

## CLI has matured
No doubt GUI has gotten stable from the days of Windows 95 but it has become more restrictive further dumbing the users down. Apple is sure leading the cause. CLI on the other hand gotten richer. Gone are the days of remembering commands by heart. There are tools like `apropos` , `whatis` and `tldr` to help you find the commands on the fly. Manual pages are easy to find and search. Plus commands have inbuilt help (with -h flag). And then there is duckduckgo :-) . In fact , finding help with commands is lot easier than trying to figure out the GUI options. Plus there are all sorts of applications on command line and there is kind of tacit revolution on to further improve CLI.

## CLI is beautiful
Gone are the days when CLI was just a black and white low resolution tty. Now we have terminal multiplexers that allow you to open as many windows as you want , split the windows , have all sorts of status bars and there are themes to enhance not only terminal but also shell experience. The ncurses UIs written in Python and GO are comparable to GUI applications and since they are born out of CLI philosophy , they let you configure every aspect of the application.

## Cloud is the new computer
One of the big advantage with CLI is the ease to get into another computer on your network (or on the internet), using secure shell. I know this is more of a developers' domain but given that cloud is a new reality, it is only a matter of time when you will be needed to access content or support someone remotely. A very common scenario is to have a larger storage desktop at home that you can get into remotely from your work laptop. Yes , both Apple and Microsoft have their graphical ways to access remote computers but rendering the entire graphical interface over internet has never been a good experience. Command line interface , on the other hand, feels so natural in remote session as if you are working on your own machine.

## Creative DNA
Everything that we consume on the smart screens - be it a laptop, smart phone , smart tv , smart watch or a smart speaker ; is developed to a very large extent on command line. Developers then test out these programs on target devices. As such command line has a creative DNA built into it where as most of the GUI, touch or Audio interfaces are for consumption. Agree you make music or edit vedios on the Macs that is kinda hard to mess around on CLI ; but writing is what programmers do all day on CLI. As a writer we can leverage  the same set of tools and workflows to please our creative side. 

Above all, There is no way to become a developer (or a technical writer) without some degree of exposure to CLI. Might as well tame the beast early on :-)

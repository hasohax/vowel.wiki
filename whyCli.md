
Discovery of ink changed the world. As a writer, pen and paper still continue to be the most accessible tools but the world never stopped. We got the typewriter, the sound of clicks and rolling blade became a new craze. Yes, people did carry their type writers with them. Some times to the beach :-) . Computer was still difficult to wrap our minds around, till we got the shining beautiful graphical interface riding on the new device - the MOUSE. The new user interface offers great comfort. We can write, research, proof, edit and finally publish from one single device that is both beautiful and portable; but we all know we seek more ..

## Less is More
True to the word - command line offers lot more than the graphical user interface. Let's say you have a file with two hundred contacts and you want to pull out the email addresses from number of fields and put it into a new file. You will probably need to leave your MS Word , pull the csv file in a spreadsheet, copy the email column into another spreadsheet and save back as a comma delimited csv. Fair enough. It will work if all the email addresses were in one field and even then it is a lot of work. All this can be done with just one command

`grep -o '[[:alnum:]+\.\_\-]*@[[:alnum:]+\.\_\-]*' EMAIL_SAMPLES.TXT | sort | uniq -i`

Reference - https://rietta.com/blog/grep-extract-e-mail-addresses-from-a-text-file/

## Information is cheap
Continuing with the example above, one can argue as to who understands this command. Frankly speaking , I don't and neither do I need to. All you need to do is search google (prefer duck duck) once and then this command is in the memory of your shell. You can store your command history as much as you want and. I have my bash history set to ten thousand. When Steve Jobs ( and or Bill Gates) forced the world into GUIs, the information was hard to come by. The manuals were bad if they were 'at all' there. There was no internet. Now, we can search across the thousands of preinstalled manuals and seek endless help from internet with simple tools on command line.

## More is less
Again with the same example , think for a minute how would we provision such a command in a Graphical User Interface - we can't. With every new, so called "user friendly" layer, the designer of the UI sacrifices a multitude of options. GUI is less Cli . Touch interface is less than GUI. Audio interface is even lesser. You get the point - more comfort means less flexibility and even so called "comfort" is a misnomer because we need to drag the mouse to click tens of buttons and then find our way through hundreds of click bait advertisements. .

## Time has come
There was a time when when there used to be one desktop in a home; that too was a luxury. So desktop had to be a general purpose machine. It was as much a coding device for mom  as a game buddy for the kid. Those days are gone. We have tablets now for content consumption, smart phones to bank and pay the bills. So what is the point of desktop? Fair point - Desktop is NOT for everyone. But if you really want to get some serious work done, command line environment on a big desktop is your friend - be it a long document, a spread sheet, long emails, social media - everything is available on command line. The missing piece is a little bit of patience in learning few core concepts and ten-ish commands.

## CLI has matured
No doubt GUI has gotten stable from the days of Windows 95 but it has become more restrictive; further dumbing the users down. Apple is sure leading the cause. CLI on the other hand gotten richer. There are tools like `apropos`, `whatis` and `tldr` to help us find the commands on the fly. There is fuzzy search to find used commands and folders. Manual pages are easy to search through. Plus commands have inbuilt help. And then there is duckduckgo :-) . In fact , finding help with commands is lot easier than trying to figure out the GUI options. Plus there are all sorts of applications on command line. There is kind of a tacit revolution on to further improve Cli.

## CLI is beautiful
Gone are the days when Cli was just a single low resolution window. Now we have terminal multiplexers that open as many windows as we want, split the windows, have all sorts of status bars and there are themes to enhance not only terminal but also shell experience. The ncurses UIs are comparable to GUI applications and since they are born out of Cli philosophy , they let us configure every aspect of the application.

## Cloud is the new computer
One of the big advantage with Cli is the ease to get into another computer on your network (or on the internet), using secure shell. I know this is more of a developers' domain but given that cloud is a new reality, it is only a matter of time when everyone will be needed to access content or support someone remotely. A very common scenario is to have a larger storage desktop at home that we can get into remotely from say work laptop. Yes, both Apple and Microsoft have their graphical ways to access remote computers but rendering the entire graphical interface over internet has never been a good experience. Command line interface, on the other hand, feels so natural in remote session as if we are working on the host machine. And it is ultra secure.

## Creative DNA
Everything that we consume on the smart screens - be it a laptop, smart phone, smart tv, smart watch or a smart speaker; is developed to a very large extent on command line. Developers then test out these programs on target devices. As such, command line has a creative DNA built into it where as most of the GUI, touch or Audio interfaces are for consumption. Agree, GUI may be better for editing complex music or long videos but creative workflow for writers is built into cli cause coding is effectively nothing but writing. 

This piece comes from my personal experience. I have been exclusively using cli tools (vim for writing , w3m for research etc) for over two years now. Writing was never more fun .. 

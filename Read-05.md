### Windows Command Line Tools 

* Why this topic matters as it relates to what you are studying in this module.

This topic taught the importance of using the command field to help troubleshooting some issues and some of the more common commands to use while navigating the directory or updating the policy. 

1. **How can you list the files in the current directory using the command prompt?**

When you open the command prompt you would then type in dir. "Let’s use the dir command. And we can list out all of the different directories that are located in this Professor folder."(Messer, 2019)

2. **How might the "sfc" command and the "gpupdate" command help in troubleshooting on Windows?**

sfc will scan the PC and look for corrupted files. "And now the sfc command processes the scan, looks through all of your operating system, and locates any files that may be corrupted." (Messer, 2019) gpupdate is a command that will update the group policies. Both of these can help in troubleshooting because by running these commands you can eliminate any corrupt files or any policies that are set in place that may be stopping the PC from running properly. 

3. **What advantages does the "robocopy" command offer over the "xcopy" command, and why is it useful for file transfers in certain situations?**

The advantage of using Robocopy as opposed to xcopy is that it can work through connectivity that may be spotty at times. xcopy would most likely loss the connection and lose the progress. "This can be especially good for wide area network or non-terrestrial links, where you may have intermittent connectivity." (Messer, 2019) 

4. **Think about any real-life scenarios from your cultural context where the use of command line tools could be beneficial. Describe one such scenario and explain how a specific command line tool would help address the situation.**

At work I would often run into a connectivity issue where the PC would state that it would be disconnected from the domain in which it would not connect to the internet via ethernet cable. From here I learned that the PC would have to be taken off the domain completely and deleted from Active Directory. I would then have to re-add it to the domain and move the PC to the correct OU in Active Directory. After gpupdate would be the command to update the policies on the PC and this would fix the issue. 

## Work Cited

Messer, P. (2019, April 22). Microsoft Command Line Tools - CompTIA A+ 220-1002 - 1.4. Professor Messer IT Certification Training Courses. https://www.professormesser.com/professor-messer-archives/220-1002/microsoft-command-line-tools/

## Things I want to know more about
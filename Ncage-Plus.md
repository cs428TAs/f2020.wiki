[Ncage Public Source Code](https://github.com/jschaf14/Ncage)

[[Ncage Team Organization]]

[[Ncage Status Updates]]

[Ncage Project Requirements](https://docs.google.com/document/d/1EcVapHSRrGDv0DFd_HL9rjTH_3BwHajFe92DoKnfjUs/edit?usp=sharing)

[[Ncage PERT and GANT Chart]]

[Ncage Design Document](https://docs.google.com/document/d/1S3fMpx7kqanWJAltKEd2Yte_TpXc0XyNA9VDRdtILN8/edit?usp=sharing)

[Ncage Test Plan](https://docs.google.com/document/d/14kLys5B7Aj35b6wx6wOm614B1_Y6aXjHMYCWO7ygD28/edit?usp=sharing)

![](https://i.pinimg.com/originals/4a/43/2a/4a432a40da30f50b98aa5549e5ad55f6.jpg)

There's an existing Chrome extension called "Ncage." The idea is that you enable it on a friend's browser and for as long as it's enabled, it will replace all images on news feeds, social media, shopping sites, etc., with pictures and GIFs of Nicholas Cage. It's hilarious (go try it out if you haven't seen it before).

The problem is, people quickly realize that something's up and the joke doesn't last long. I think it would be funny to make a similar Chrome extension, but one that has a configurable level of intensity. The user can opt for a less aggressive replacement of images; say 1/10 images would be replaced rather than all of them. That way, it could be months before the victim catches on. They'll just start seeing a whole lot more Nicholas Cage than they're accustomed to.

If we have time, we could even add extra libraries of alternative images. Toilets, bananas, Justin Beiber, burritos, whatever. We could even set up additional rules, like text replacement, random rickrolling, or whatever else we can think of.
The end product would be a Chrome extension that anyone could download and install to prank their friends.

Code reviews:
* Riley Parish
> I performed a code review. I think code reviews are valuable for a number of reasons. It's easy to miss small things sometimes, and a code review from another team member can catch mistakes that might have otherwise caused a problem. Code reviews and suggestions can also help improve code readability because it's easy to write code that you fully understand but may not be as clear for someone else. Another reason is that there are numerous ways to solve any given problem and it can be really beneficial to just to have another set of eyes looking at the problem. The more people think about the problem, the better the final solution will be (generally).

* Joseph Schafer
> I reviewed Tayvin Woodall's code. It was helpful to review his code because I was able to see his different approach to solving the image sizing issue and then input from Riley Parish about a different solution that may be more robust. A code review may also help in making the code simpler and easier to read.

* Nathan Nelson
> I performed a code review. I think that the main thing I learned from this process was that it's important to get everyone's feedback (or at least give everyone a chance to look at the code) before accepting the changes; there was an issue that one person brought up after two people had already OK'd the code and it had been formally accepted. It was easy to revert the changes and fix the issue, but this just highlighted for me the importance of not being hasty to accept changes.

* Wyatt Houston
> I performed some code reviews for my teammate's code. It was very enlightening to see everything unfold. I OK'd a change too early since the logic was sound and being quite late at night I didn't remember to see how well it integrated with everything else and as such there were some minor problems. See Nathan's comment above. Being a computer engineering student, doing code reviews is not usually part of my day to day homework so it was cool to learn rather hands-on how they are done and what can go wrong if you don't do them/do them wrong

* Tayvin Woodall



Team:
* Riley Parish (Project Manager)
> * Manage communication between individuals on project
> * Assign and review weekly tasks to individuals as needed to assure that the project stays on schedule
> * Maintain the vision for the overall project
> * Work with all other members to prioritize features and deliverables
* Joseph Schafer (Chief Architect & QA Officer):
> * Define overall project specifications
> * Design application architecture by understanding relationship between all working parts
> * Standard code practices
> * Help with coding where needed (mostly structure and communication between pieces)
> * Writes test cases to ensure code is quality and does intended outcome
* Nathan Nelson (Resident UI Expert)
> * Understand the UI framework that Chrome Extensions are expected to use
> * Design and implement the UI for the extension
> * Be responsible for debugging UI issues
> * Assist in design and implementation of the communication strategy between the UI and the rest of the extension
* Wyatt Houston (Master of Integrations)
> * Understand how chrome extensions operate.
> * Ensure that the extension we create will work
> * Provide JS support where possible
> * Inspire lighthearted mirth where acceptable (and probably where unacceptable too) with bad jokes and puns
> * Try to break the extension by testing it n stuff
* Tayvin Woodall (Master Chief of Javascript Lead)
> * Design asynchronous architecture to fulfill specific feature requirements
> * Establish data communication techniques between classes
> * Design templates for JS methods 
 
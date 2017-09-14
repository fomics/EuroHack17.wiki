Survey responses as of 14.09.2017:  20

A ten-question survey was distributed to all EuroHack17 participants, split into 6 questions about the pre-hackathon experiences and preparation, and 4 on the hackathon week itself. 

## Pre-hackathon questions 

* The hackathon participants had varying levels of experience in GPU programming with 4 each responding they were "experienced" or "intermediate" and 6 each claiming to be "somewhat" experienced or "inexperienced".

* 17 out of 20 had "excellent" or "good" parallel programming experience.  They had background with many different parallel programming paradigms, generally OpenMP, MPI or Pthreads, or CUDA C, but a smaller number with TBB, CoArray Fortran, OpenCL, CUDA Fortran, or GPU-accelerated libraries.

* Only 2 had tried out the online-training offered by NVIDIA. _(Organizer's note:  We need to try harder to offer this much earlier to the participants: 1 or 2 weeks before the hackathon is not sufficient.)_

The teams were expected to draft a strategy **before the hackathon** for porting to GPUs.  The approaches they chose were:

* The most popular paradigm was CUDA C++, used by over half of the participants.

* OpenACC was nearly as popular, with 6 responses for OpenACC+Fortran and 2 for OpenACC+C/C++

* Only a few responses for "CUDA-accelerated libraries _(Organizer's note: essentially 2 teams)_, CUDAFortran (1 response).

* 5 responses of "did not try to port to GPUs before hackathon" indicate that the participants might not have started porting, or did not even choose a strategy.  _(Organizer's note: we did go to great length to connect the mentors with the teams about a month before the hackathon, but there is the possibility that that contact was not sufficient.)_

Surprisingly most of the participants did _not_ hear about the hackathon through CSCS announcements or event page, or the ORNL hackathon page, a surprise for us.  12 out of 20 reported essentially "word of mouth".  

_(Organizer's note: this year, in contrast to 2016, we made an extensive effort to "spread the word" by notifying colleagues about the hackathon, and also suggesting it directly to teams we felt had good promise for GPUs.  This made all the difference: 15 applications in 2017 (10 accepted) compared to 5 applications in 2016 (5 accepted).  We will continue this "full court press" for the next hackathon.)_

## Hackathon questions

### What did we do right?

The hackathon organization was praised frequently, as was the high quality of the mentors.  There were several positive comments concerning having as few scrums as possible and no presentations at all:

> Minimal formalities and maximal coding sessions, carefully assigned mentors. 

>  Enough time to work on the code 

>  Leave a lot of time to work and bring experts 

We had some concerns about the remoteness of the venue, but there were a few compliments:

>  Venue was great, mentors were helpful, quick access to Daint to test things 

>  Good location, lots of support available! 

>  the venue you picked was really great! 

But the commentary in the suggested improvements (below) indicates that the venue was a two-edged sword.

### Tell us something we could improve:


There were some great suggestions for us, which we will incorporate into future hackathons:

>  To say something, I would say introduce the experts to everyone the first day

>  List compiler vendor limitations 

>  Pre-organisation - sharing information about the goals, current status and the code of the participants.

>  If anything, I would say that the schedule on the last day was not optimal, as the final presentations need some time and then people had to hurry to grab some lunch before catching the bus. A more relaxed closing would have been nicer. 

The scrums are always a topic in the surveys, and this year was no exception:

>  less scrums, I think a presentation at the beginning and a presentation at the end are sufficient 

>  I like the idea of the scrums but I didn't get much out of them, honestly. 

_(Organizer's note:  acting on these repeated comments, the number of scrums has gone down from a total 7-8 to 3 this year, with two of those being brief "here are the problems we are encountering" formats.  I did get the impression this year that the parallel programming experience level has now become so high, all the teams wanted to do was work straight through the day.  Shall we consider reducing the number of scrums even further?)_

There was other feedback we can sympathize with, but which would be hard to implement in practice:

>  Placing more focus on CUDA, or providing dedicated sessions for detailed GPU programming. This may call for a continous planning throughout the year. 

There were a couple of comments about the mentors:

> may be mentors with not only HPC tools expertise but also algorithmic experts from domains

> mentors lack some detailed C++ experience/knowledge of cuda limitations 

_(Organizer's note: Unfortunately it is really hard to get mentors for these events. We try make it clear that they are financing their own travel, come with a variety of skills, and we try our best to map those skills to the projects which have been accepted.)_  

The remoteness of the venue also raised a couple of responses:

>  Hotel location can be more reachable 

>  Could have been closer to Lugano (in the city directly)

>  A meeting place where you can actually go somewhere else for dinner and have more choice

>  I'm note sure the choice of the isolated location is the best one considered the logistic problems and limited benefits. 

> Also, remote venue made travel difficult for some local collborators who didn't wish to stay overnight. 


_(Organizer's note: this was also a cause of concern with us. When we proposed the Serpiano option, the hackathon organization team felt the seclusion would be conducive to a focussed effort (it was), and we were happy to get some positive feedback also (above).  But the main problem is getting the local mentors to the venue and back home at night.  For this reason alone, we will probably hold future hackathons in a more practical location next time, either in central Lugano or Zurich, close to the CSCS mentors.)_

Several comments were specific to the hotel:

>  the room got a bit hot on the afternoon 

>  More variety of soft drinks would be nice 

>  More unhealthy snacks

>  Cookies during the afternoon sessions 

>  better coffee (preferable with coffee machine), a bit more snacks and fruits 

>  Waiting on food was rough. 

_(Organizer's note: to the hotel's credit the catering was quite healthy, but it would have been nice to have more than just apples in the afternoon (an orange or two would have been a welcome change).  We will pass the above commentary on to the hotel.)_

Also there was feedback about the hotel's wireless network:

>  Internet connection was a problem from time to time, sorry I cannot think of anything else... 

>  wifi...

_(Organizer's note:  this was a surprise to us.  The hotel had had connectivity problems in past events, but this year had a dedicated fiber channel installed.  We tested this well in advance and found excellent throughput.  The topic also did not come up during the hackathon, as it had frequently in past events in Serpiano.)_

We were ecstatic about following numerical results:

### How would you rate your overall experience at the EuroHack17 (5=best, 1=poor)

4.58

### How likely are you to recommend and/or attend a future hackathon? (5 = very likely, 1=unlikely)

4.60
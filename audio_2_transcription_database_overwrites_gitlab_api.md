# Meeting Transcription: Database Overwrites & GitLab API (`AUDIO-2026-12-03-22-37-25.m4a`)

**Sai:** Yes, from the GitLab, yeah. That's correct.

**Shyam:** All right. Mhm. Sai, how do you propose to, you know, run this from the batch job, okay? And, you know, because the first time when you run, it will be populating the tables and fields. And once we do that, we... this might override the old values and all. So how are we planning to do the save point and restore in this case?

**Sai:** Um, sorry Shyam, I missed something. Sorry?

**Shyam:** Yeah. What I am saying: right now there are a set of database tables, okay? 

**Sai:** Yeah.

**Shyam:** And they are populated—some fields are populated correctly, some fields are populated incorrectly. 

**Sai:** Mhm.

**Shyam:** Once this automatic, you know, scraping of the GitLab pipelines is done and your new tables and the old tables get populated, all our data gets overridden. So we lose a lot of old information, even though that is half-cooked. Right? 

**Sai:** Okay, okay.

**Shyam:** So how do we ensure that if this job is not doing the task correctly, how do we go back to the original state?

**Sai:** Okay, got it. Uh, I need to check, uh, Shyam, on this one. Yeah.

**Shyam:** Yeah. Nate, Nate, you are getting me, right? What I am trying to say?

**Nate:** Yeah, I guess the question, Shyam, is: are we going to keep that data or are we just going to nuke it? Because we have... everything's unreliable in the database.

**Shyam:** Yes, exactly.

**Nate:** Outside of the on-prem stuff. So if we're going to be—if we're going to do this, don't we have to, you know, do the thing that Tone was doing? Nuke everything out anyways, and then run it back in?

**Shyam:** How old GitLab pipeline data is existing? Like, is there any timeline or is it, you know, since the beginning, since the epoch?

**Nate:** I think that as far as what Dev Tools keeps—is that what your question is?

**Shyam:** Yes, the logs. So I am not sure if the logs are available for, you know, let's say a pipeline which was executed three years back. I'm just speculating. It might be already present, but did we check it?

**Nate:** So what are you gaining out of the logs themselves?

**Shyam:** There are a lot of information which Sai is talking about capturing, which needs to be extracted from the pipeline logs, right?

**Nate:** No, from the API. So I guess the question is, what...

**Shyam:** Okay, so you are saying GitLab API, not scraping the GitLab pipeline logs.

**Nate:** Right.

**Shyam:** Okay.

**Nate:** So at the end of the day—at least that's my understanding of what Tone was doing, and I think that's what the existing one does, right? It just uses the GitLab API, goes out there and pulls that data from whatever data repository that they have. It does not look at the logs themselves. So at the end of the day, how—you know, it's a legit question—how long ago, you know, do we have, or how long does the data... how long is it maintained? I mean, is basically your question.

**Shyam:** Yes, yes.

**Nate:** And I have no answer to that question. I only know that what we have for AWS is pure garbage. So at the end of the day, if it's the on-prem stuff, I mean, that's no longer, you know, the FAA scenario that Roland's talking about, right? You know, at least I don't think that they're going to come back and say, "Well, what was running on-prem, you know, X amount of time ago on an incident that we don't know about." Right? I think it would be more along the line—and maybe that's speculation—but it's a good question to ask.

**Shyam:** Okay. Sai, you kindly take a note of it.

**Sai:** Yeah, sure, sure, Shyam.

**Shyam:** Using this GitLab API, I understand we will be able to capture the state and all—how long a stage took, when it started, when it completed, it completed success or not. But what about those image IDs and all? Image ID which got created as a part of the pipeline, do you think it is accessible via the GitLab API? I'm not sure, I'm just asking.

**Nate:** I'm guessing that you're going to have to generate that, Shyam. Unless you're going to go across to Nexus to do cross-validation. I think that's what Tone was doing as well.

**Shyam:** Hmm. Yeah, that cross-validation would be needed because otherwise, for the release artifact we can generate, right? Because for the release, we know that the version is coming from the config file. But for the dev environment, it is the SHA, right, which is getting appended to the image. So that SHA would be present in the log, and might—I'm saying might, not sure—so it might not be available via the GitLab API and scraping might be needed. I might be totally talking wrong, but just a thought.

**Speaker 4:** Actually, we already have one variable, Shyam, so we are storing that value in that... you know, script. Commit SHA is something that we name.

**Shyam:** Huh? Yeah, but that needs to be made accessible to the job, right? How will it read it?

**Speaker 4:** So we can pass through that...

**Shyam:** See, there are two things, okay? So when the pipeline is running, that will be populating the database. That's one way. Again, there is a sweep process which will be running at an interval, okay? And that will also, you know, using the GitLab API, will, you know, capture the data into the database. Right? So there are two ways the database could be populated. Are we talking about both these approaches or are we talking only about online—so as and when the pipeline runs, it gets populated? I think we are talking about both, right?

**Sai:** Yes, we are.

**Shyam:** So if we are talking about both, so in online case, when the pipeline is running, you will be able to pass the SHA and all to store it as the image ID. However, when you are running it as a job, then that will not be available in the same way. Right? So you might need to manufacture a way or come up with an approach of fetching certain information during that.

**Sai:** Okay. Job means I mean, we'll be scheduling every day some certain time—we need to trigger the pipeline like that? The job you are saying, Shyam?

**Shyam:** Yeah, I was thinking. I might be wrong, others might have a better suggestion, but during the off-peak hours, there will be a job to fetch, sweep this, and populate the missing data. You know, once we run it for the first time, it will be doing for all the pipelines, but subsequently it will be only checking for the past 24 hours of data. Right? So...

**Nate:** You're correct, Shyam. That was the last ask.

**Shyam:** Okay. So Sai, you are getting my point, right? I'm not trying to derail you. 

**Sai:** Yeah, yeah.

**Shyam:** I'm just trying to give you the bigger picture—like the different directions where this is going to, you know, you need to attack this problem.

**Sai:** Yeah, yeah, sure, sure.

**Speaker 5:** You want to start with a clean slate?

**Shyam:** What is that? No, no, no! *(laughs)* No, please!

**Nate:** So Shyam brings up a really good point in which if we have two different ways of populating the same data, that's not very good. So we got shot down when proposed that we just run the sweep job. But at the end of the day, you might want to consider just running one pipeline's worth of the sweep job, right? So the same code could be leveraged between two different systems. So instead of having all the endpoints after the pipeline is done, or maybe you, you know, thread something out to say wait for the eventual job, just keep on queuing it back and then call that same code. Because at the moment, you're going to have two very different systems, right? A batch job that's going to be manufacturing artifacts and cross-validating against Nexus, and one that's going to be calling it with a job entry. That sounds painful, but maybe not.
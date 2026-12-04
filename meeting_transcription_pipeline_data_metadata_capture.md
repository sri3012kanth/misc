# Meeting Transcription: Pipeline Data, Logs, and Metadata Capture

## Summary of Key Topics
* **Artifact & Log Missing Data:** Discussion on missing artifact data and stage logs specifically for REST and JMS applications compared to batch jobs.
* **GitLab API vs. Log Scraping:** Evaluating whether to use the GitLab API directly or scrape pipeline logs to gather metadata (such as image IDs, SHAs, and artifact names).
* **Batch/Sweep Job vs. Real-Time Pipeline Capture:** Analyzing the architecture of running a scheduled "sweep" batch job versus triggering data capture immediately upon pipeline completion.
* **Data Reliability & Retention:** Addressing data overwriting concerns, pipeline retention policies in GitLab, and handling edge cases like manual pipeline cancellations or network volatility.

---

## Transcript

**Speaker 1 (Raghav):** 
Sai, if you look at the chart, right? I pasted one similar story. So this is greater for catering. So for them, right? So only for REST and JMS apps, right? It is missing artifact data, stage logs. So let's say whenever any pipeline fails, right, they are unable to get the error logs. So these three issues they mentioned in the story. 

So when I did analysis, right, this is happening only for REST and JMS. Since sidecar is having the same on-prem code, right? So it is having `/deploy` endpoint. So it won't—I mean, the data won't be missing for batch jobs. Only for REST and JMS, the data is missing. So for that, right, when I did some initial analysis, I raised one MR, Sai. Once you have some time, right, just run it through Kiro once. That MR and whatever gaps you identified, right, through on-prem and AWS. So most of the things will be fixed. I mean, if you look at this MR, right, all the things are done through pipeline code. So we have one `/log-entry` endpoint, which will be inserting all the logs. Let's say we are having multiple stages, right? So each stage logs will be inserting through `/log-entry` endpoint. 

So I raised an MR already. I just pasted in the chat, Sai. Once you have some time, right, just cross-verify both approaches. I mean, if this is fixed, right, then we don't need to create a new table or we don't need to implement new endpoints. So for GitOps stage deployments also, right, it is not holding the deployed version, right? That's also there in both Crewe and Catering. So for that also, if you open that MR, right, in the GitOps stage, I made a few changes. I mean, that will be inserting whatever artifact deployed, right? So it will update through that `/log-entry` endpoint itself. 

So before creating these tables, right, just compare both the things and whatever is efficient, right, you can follow that approach, Sai. But when I did this analysis for Catering, right, I could see this is happening only for REST and JMS apps.

**Speaker 2 (Sai):** 
Okay.

**Speaker 1 (Raghav):** 
So for batch jobs, it won't cause any issues because the same code `/deployment` endpoint will be there for batch jobs. So it won't cause any issues for batch jobs, as per my understanding. You can just cross-verify once, Sai.

**Speaker 2 (Sai):** 
Yeah, yeah, sure, sure, Raghav. So I'll check your MR and compare both these things. Yes, from the GitLab, yeah.

**Speaker 3 (Nate):** 
All right.

**Speaker 4 (Shyam):** 
Sai, how do you propose to run this from the batch job, okay? And, you know, because the first time when you run, it will be populating the tables and fields. And once we do that, this might overwrite the old values and all. So how are we planning to do the save point and restore in this case?

**Speaker 2 (Sai):** 
Sorry Shyam, I missed something. Sorry.

**Speaker 4 (Shyam):** 
Yeah. What I am saying, right now there is a set of database tables, okay? And they are populated—some fields are populated correctly, some fields are populated incorrectly. Once this automatic scraping of the GitLab pipelines is done and your new tables and the old tables get populated, all our data gets overridden. So we lose a lot of old information, even though that is half-cooked. Right? So how do we ensure that if this job is not doing the task correctly, how do we go back to the original state?

**Speaker 2 (Sai):** 
Okay. I need to check, Shyam, on this one. Yeah.

**Speaker 4 (Shyam):** 
Yeah. Nate, you are getting me, right? What I'm trying to say?

**Speaker 3 (Nate):** 
Yeah, I guess the question, Shyam, is are we going to keep that data or are we just going to nuke it? Because everything's unreliable in the database outside of the on-prem stuff. So if we're going to do this, don't we have to do the thing that Tone was doing—nuke everything out anyways, and then run it back in?

**Speaker 4 (Shyam):** 
How old GitLab pipeline data is existing? Like, is there any timeline or is it, you know, since the beginning, since the epoch?

**Speaker 3 (Nate):** 
As far as what Dev Tools keeps, is that what your question is?

**Speaker 4 (Shyam):** 
Yes, the logs. So I'm not sure if the logs are available for, let's say, a pipeline which was executed three years back. I'm just speculating. It might be already present, but did we check it?

**Speaker 3 (Nate):** 
So what are you gaining out of the logs themselves?

**Speaker 4 (Shyam):** 
There are a lot of information which Sai is talking about capturing, which needs to be extracted from the pipeline logs, right?

**Speaker 3 (Nate):** 
No, from the API. So I guess the question is what...

**Speaker 4 (Shyam):** 
Okay, so you are saying GitLab API, not scraping the GitLab pipeline logs.

**Speaker 3 (Nate):** 
Right.

**Speaker 4 (Shyam):** 
Okay.

**Speaker 3 (Nate):** 
At the end of the day, at least that's my understanding of what Tone did, and I think that's what the existing one does, right? It just uses the GitLab API, goes out there and pulls that data from whatever data repository that they have. It does not look at the logs themselves. So at the end of the day, that's a legit question: how long ago do we have, or how long is the data maintained? That's basically your question.

**Speaker 4 (Shyam):** 
Yes, yes.

**Speaker 3 (Nate):** 
And I have no answer to that question. I only know that what we have for AWS is pure garbage. So at the end of the day, if it's the on-prem stuff, I mean, that's no longer the FAA scenario that Roland's talking about, right? At least I don't think that they're going to come back and say, "Well, what was running on-prem X amount of time ago on an incident that we don't know about?" I think it would be more along—and maybe that's speculation—but it's a good question to ask.

**Speaker 4 (Shyam):** 
Okay. Sai, you kindly take a note of it?

**Speaker 2 (Sai):** 
Yeah, sure.

**Speaker 4 (Shyam):** 
Using this GitLab API, I understand we will be able to capture the state and all—how long a stage took, when it started, when it completed, if it completed with success or not. But what about those image IDs and all? Image ID which got created as a part of the pipeline, do you think it is accessible via the GitLab API? I'm not sure, I'm just asking.

**Speaker 3 (Nate):** 
I'm guessing you're going to have to generate that, Shyam. Unless you're going to cross to Nexus to do cross-validation. I think that's what Tone was doing as well.

**Speaker 4 (Shyam):** 
Yeah, that cross-validation will be needed because otherwise, for the release artifact we can generate, right? Because for the release, we know that the version is coming from the config file. But for the dev environment, it is the SHA, right, which is getting appended to the image. So that SHA would be present in the log and might—I'm saying might, not sure—so it might not be available via the GitLab API and scraping might be needed. I might be totally talking wrong, but just a thought.

**Speaker 5:** 
Currently, we already have one variable, Shyam. So we are storing that value in that flag in our script—commit SHA or something.

**Speaker 4 (Shyam):** 
Yeah, but that needs to be made accessible to the job, right? How will it read it?

**Speaker 5:** 
So we can pass through that environment, Shyam.

**Speaker 4 (Shyam):** 
See, there are two things, okay? So when the pipeline is running, that will be populating the database. That's one way. Again, there is a sweep process which will be running at an interval, okay? And that will also, using the GitLab API, capture the data into the database. Right? So there are two ways the database could be populated. Are we talking about both these approaches, or are we talking only about online—so as and when the pipeline runs, it gets populated? I think we are talking about both, right?

**Speaker 2 (Sai):** 
Yes, we are.

**Speaker 4 (Shyam):** 
So if we are talking about both, in the online case, when the pipeline is running, you will be able to pass this SHA and all to store it as the image ID. However, when you are running it as a job, then that will not be available in the same way. Right? So you might need to manufacture a way or come up with an approach of fetching certain information during that.

**Speaker 2 (Sai):** 
Okay. Job means, I mean, we'll be scheduling every day at some certain time, we need to trigger the pipeline like that? The job you are saying, Shyam?

**Speaker 4 (Shyam):** 
Yeah, I was thinking—I might be wrong, others might have a better suggestion—but during the off-peak hours, there will be a job to fetch, sweep this, and populate the missing data. Once we run it for the first time, it will be doing it for all the pipelines, but subsequently it will be only checking for the past 24 hours of data. Right?

**Speaker 3 (Nate):** 
You're correct, Shyam. That was the last ask.

**Speaker 4 (Shyam):** 
Okay. So Sai, you are getting my point, right? I'm not trying to derail you. I'm just trying to give you the bigger picture, like the different directions where this is going to—you know, you need to attack this problem.

**Speaker 2 (Sai):** 
Yeah, yeah, sure, sure.

**Speaker 3 (Nate):** 
You're also going to give him your reasoning, Shyam?

**Speaker 4 (Shyam):** 
My reasoning? No, no, no. No, please.

**Speaker 3 (Nate):** 
So Shyam brings up a really good point in which if we have two different ways of populating the same data, that's not very good. So we got shot down when proposed that we just run the sweep job. But at the end of the day, you might want to consider just running one pipeline's worth of the sweep job, right? So the same code could be leveraged between two different systems. Instead of having all the endpoints after the pipeline is done, maybe you just thread something out to say wait for the eventual job, just keep on queuing it back and then call that same code. Because at the moment, you're going to have two very different systems, right? A batch job that's going to be manufacturing artifacts and cross-validating it against Nexus, and one that's going to be calling it with a job entry. That sounds painful, but maybe not.

**Speaker 6 (Roland):** 
Yeah, you're suggesting... I agree with you, one way to do it. But if we use GitLab as the source as opposed to the logs, what do we miss out of the logs? That was another key point. Is there anything we're missing?

**Speaker 3 (Nate):** 
The runtime variables or things that are manufactured by the actual pipeline steps. So if, for example, the composition of the name for the artifact for the S3 bucket, or the batch job, or the image tag itself—if there is anything that is being built to be able to define that that's currently being dumped in the logs and is not available from the API, then that inference or reconstruction would have to be done by the batch job, unless you did actually do some sort of screen scraping and you validated that data is being outputted into those logs. 

So I think the last effort here with Tone was he was reconstructing those artifact names on the basis of whatever the naming convention was in the background pipeline code. But it's been a while, so I could be mistaken. Shyam, please feel free to weigh in there.

**Speaker 4 (Shyam):** 
Yes. Yeah, you are correct.

**Speaker 6 (Roland):** 
But that's not good either. You're speculating. Not you, but the code is speculating because other code could have been changed that changes the way it gets derived.

**Speaker 3 (Nate):** 
Yep, yeah. You are correct. If there are modifications, you could definitely end up with some inconsistencies.

**Speaker 6 (Roland):** 
But the things you mentioned in the logs, we miss those anyway if we don't—if something goes wrong with the process during the pipeline at this stage, if we created a stage. Right?

**Speaker 3 (Nate):** 
Yep. Yeah, if for whatever reason that call failed or there's some sort of blip, some sort of disconnect, we would have to come up with a mechanism of reconstructing it anyways. So yeah. So Sai, have you looked at the batch job to populate this data? Do you have gap analysis?

**Speaker 2 (Sai):** 
For the batch job, not yet, Nate. So I need to look at the batch job.

**Speaker 3 (Nate):** 
Okay. So there's a current version of it that obviously will not work for anything outside of on-prem. Okay. So that is in the existing codebase, the catch-up functionality. So you can certainly take a look at that, but you'd definitely have to go take a look at what is currently being generated for any naming convention that's being used for those artifacts or any other data points that are not currently exposed through the GitLab API. That would be the gap analysis.

**Speaker 2 (Sai):** 
Yeah.

**Speaker 6 (Roland):** 
So there's different sources. Yeah, that's where our problem is. So this is metadata capture, right? And we're trying to capture runtime and source from the same source. When I say source, I'm talking about GitLab, right? That's all about source. And then there's the implementation, which is in AWS and Argo, right? 

So I've worked with a lot of metadata in the past and we'd always go scan the appropriate source, right? So the runtime system should be scanned, but that brings up a whole another complexity, right? Scanning AWS to get the information—that's what should happen. But that's a whole another deal. I had to just say that just so I could hear myself say it, because that's the right way to do it. Okay. Well, okay, so we need to do more analysis. Sai, are you understanding what we're talking about—the issues and stuff? Yeah.

**Speaker 2 (Sai):** 
Yes, yes. Yeah, I'm making a note of that.

**Speaker 6 (Roland):** 
Because if we miss—if we somehow fail—and I would say the failure during the run, the pipeline run, is that less of a chance now? Is that much more rare than it was on-prem?

**Speaker 3 (Nate):** 
So it kind of depends on what you're going to do with the database. So in today's world, you're still logging into the SI database, which was done purposefully. Right? So if you're going to take this all the way to production, I would think that you're far less likely to have an interruption to the tracking like you do today. This was really—that disconnect with AWS was all born out of maintenance that was being done from the database team.

**Speaker 6 (Roland):** 
Yeah, okay. That was the only typical issue or the only issue that occurred was because it's a maintenance or doing a switchover or whatever, right?

**Speaker 3 (Nate):** 
Right. So that's definitely where that focus came from for disconnecting it. There was some network volatility in that timeframe as well. So at the end of the day, there was, whether that was caused by again something that was being tweaked in the load balancers or something that was patching occurring, right—patching for the Linux boxes. In this particular instance, that should certainly be mitigated by you're now effectively inside of the same network, right? So you shouldn't have the network hop blips that we would have had. Patching is still a problem, but in a different way, right? It would be our own internal patching. If you're doing a deployment of the service, are you going to truly have a rolling deployment so that you're not interrupted? So I think the volume got turned way down by AWS, minus the database. That's what I'm trying to say.

**Speaker 6 (Roland):** 
So if we go with that route, then it's much more rare. It still can happen, because we don't want this process to get in the way of the deployment. But how long are the logs available? The pipeline logs?

**Speaker 3 (Nate):** 
So Bill, do you remember? I think at some point Dev Tools was talking about cleaning stuff up. Was that like three years? Bill, if you're talking, you're on mute.

**Speaker 7 (Bill):** 
Sorry, could you repeat that? Sorry.

**Speaker 3 (Nate):** 
No problem. So at one point in time, Dev Tools was coming back to us about information cleanup in GitLab. And pipelines was part of that, right? Do you happen to remember offhand how long pipelines stick out there?

**Speaker 7 (Bill):** 
I have to ask. Let me ask our team and get back to you on that. I remember he said it stays there, but I need to double-check. I'll double-check and just post it here in this chat. So how long the history of it, right? How long they keep the artifacts?

**Speaker 3 (Nate):** 
Yeah, how long the...

**Speaker 7 (Bill):** 
Oh, it's controllable by us, right, Nate? In pipelines? The GitLab pipeline metadata itself.

**Speaker 3 (Nate):** 
The pipeline metadata, okay.

**Speaker 7 (Bill):** 
I'll check with them and then post the update here.

**Speaker 3 (Nate):** 
Awesome, thanks.

**Speaker 4 (Shyam):** 
I'm guessing that for the job artifacts, maybe 30 days by default, I guess. I'm just guessing.

**Speaker 6 (Roland):** 
Why can't we look at those logs after the pipeline is run? Can we operate on the logs after the pipeline's finished? Does that make more sense? So we get triggered when the pipeline completes. We get triggered.

**Speaker 3 (Nate):** 
You just can't guarantee that the pipeline is going to complete, though. That's the one problem, right? That's why I mentioned picking up a separate observer build that basically says regardless of when this job ends, I'm going to go kick off the recording.

**Speaker 6 (Roland):** 
Do the logs get deleted if it fails, if the pipeline fails?

**Speaker 3 (Nate):** 
No. What do you mean by logs?

**Speaker 6 (Roland):** 
Well, what's the information that when the pipeline's running, metadata that we're grabbing—where is it stored? Isn't it stored in the logs?

**Speaker 3 (Nate):** 
So I'm not really sure what the—so we have two different things, right? One is metadata about the job steps that are being executed, and the other ones are the visual logs that are being output by our pipeline code. Right? So the metadata is going to be well-formed information about each individual job step, right? 

*(Background voice interrupts briefly)* 

Sorry, somebody was talking in the background there, Tone. So in any case, there's two different levels here, right? One is just the formulated, well-structured data that you get from the pipeline API, and then there would be the log information, which would just be raw text that we're outputting. Right? So that we control the output of the logs. For the most part, most of the information that's being dumped out there is coming from our own pipeline code. That's not parsable to my knowledge from the GitLab side of the fence. So I don't even know that we've actually sampled the logs themselves, but we definitely have gone against the GitLab APIs to basically say, "Hey, give me the repo information, give me the pipeline information, give me the job step information, and then wire that all together." 

And it looks like that data is there forever, from what Abdullah just said. So at the end of the day, the only other question would be if there's something that we were going to actually go out and parse out of the logs—like Shyam mentioned going out and saying, "Okay, we dumped out the artifact name in there. Go to that log and now sweep through it, parse out the artifact name so that it can be used to then populate into the database." Right? So that would be something I'm not aware of, if you can get the log information. I have to believe that you can, and if it's available forever then life is good. But that would mean that you have to then well-form your data on the output, which right now is just log information. Right? Not saying you can't search for artifact ID and find it, but yeah, that would be a different thing. 

At the end of the day, those jobs can hard-terminate—a user can stop them, right? So you can't have a finalized step in the pipeline to then trigger the recording. That's basically where you'd have to trigger the recording off the start point with some sort of observation. But if you can do that, then you can have the same code populate both of them and we get out of this endpoint nightmare.

**Speaker 6 (Roland):** 
Right, yeah, yeah. That's the path I'm going down is to get around that. So maybe I should state it like that: so the information that's available while the pipeline is running, is that also available after the pipeline completes? And I think you thought it is.

**Speaker 3 (Nate):** 
Yeah, I mean I guess it depends on—again, if we're talking about state information, things that are going on screen at any given point in time, that's all coming off of the APIs. So at the end of the day, is there some other metadata that isn't available after the fact? It's possible, but for our purposes, again, the catch-up job and the stuff that Tone was writing all operated off of the GitLab APIs. That data sticks around, and Bill said it's out there forever. So long story short, for our purposes, for our needs, the data during the run and the data after the run—same data.

**Speaker 6 (Roland):** 
Okay. Then it's just a matter of a trigger mechanism to tell us to run after the pipeline is complete, whether it fails or not.

**Speaker 3 (Nate):** 
Yep. Yeah, I mean if there's some hook that you can put into GitLab to say regardless of how this pipeline ends—if it's a normal pipeline run and ends this way, or if there's some sort of interrupt occurs, do this callback hook. If there's a guarantee of that—or not a guarantee, it doesn't have to be perfect because we have to run the sweep process anyways, right, for what we've been told. So long story short, if you have something that's reliable, whatever, 95% of the time, it would be a worthwhile question to say, "Hey Roland, this is going to catch 95% of your job runs, 5% of it will be caught by the sweep." I mean, that might be suitable. Nothing says that you have to run it every 24 hours; you can run it every hour. So 5% of the jobs you catch 20 minutes later.

**Speaker 6 (Roland):** 
Right. That would be a good approach because then it's creating a more stable process. It's consistent.

**Speaker 3 (Nate):** 
Yeah, I mean if there's any—if you've got an ear and you can carve out the sweep process itself rather than going down the road... maybe there's an easy way of putting that hook in. But otherwise, yeah, the sweep process itself, if that was the only thing going on, even if it kicked off, ran, kicked off again, ran—that might be a simpler mechanism than trying to hook in and trying to account for all these scenarios. But that's what got shot down last time. Maybe it was just timing.

**Speaker 6 (Roland):** 
That was, yeah, to me that was timing. Yeah, that it'd be done when the job's done. So we can probably negotiate on that. And again, that's what I was thinking.

**Speaker 3 (Nate):** 
What about the install steps? Right? So that's one thing that I will say is that for on-prem, all of this was necessary because of the install steps were still going in the logs. So I'm not sure what we're capturing out of the sidecars. Because the sidecar code is the on-prem code modified. So at the end of the day, and I guess Shyam, maybe you know, I don't think we—are we capturing log information from the sidecar?

**Speaker 4 (Shyam):** 
No, no, Nate. We are not capturing. But I think when I was working on this long, long back, I think I was able to capture the artifact name and the server name where it was getting deployed.

**Speaker 3 (Nate):** 
Captured from where?

**Speaker 4 (Shyam):** 
I manufactured the name and passed it as a part of tracking the parameter.

**Speaker 3 (Nate):** 
Gotcha. So I guess the question would be, the wrinkle here would be: what from the box—right, that's the thing we wouldn't have access to, if anything—what from the box would we not have for a sidecar run from a GitLab job that kicked after the pipeline ended immediately?

**Speaker 4 (Shyam):** 
No, we would be having everything, and the reason is that we are unpacking the batch jobs on the path which is configured in the GitLab CI/CD file. Okay. So we don't need to go there and see that it is unpacking or not. We can just assume it from the CI/CD file that this is the path where it is getting deployed.

**Speaker 3 (Nate):** 
Check. Okay. So Tone, if Shyam doesn't see any issue with the sidecar, that's the only wrinkle that I can think of. So otherwise, everything should be able to be reconstructed out as a post-job step, or a post-pipeline step. Yeah.
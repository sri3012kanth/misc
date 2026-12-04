# Meeting Transcription: Metadata Sources, Runtime Scanning & Batch Jobs (`AUDIO-2026-12-04-10-10-48.m4a`)

**Bill:** Yeah, you're... are you suggesting to... I agree with you, one way to do it. But if we use GitLab as a source as opposed to the logs, what do we miss out of the logs? That was another key point. Is there anything we're missing?

**Nate:** The runtime variables are things that are manufactured by the actual pipeline steps. So, you know, if, for example, the composition of the name for the artifact for the S3 bucket, or the batch job, or, you know, the image tag itself—if there's anything that is being built to be able to define that that's currently being dumped in the logs and is not available from the API, then that inference would have to be done, or that, you know, reconstruction would have to be done by the batch job, unless you did actually do some sort of screen scraping and you validated that that data is being outputted to those logs. So I think the last effort here with Tone was he was reconstructing those artifact names on the basis of, you know, whatever the naming convention was in the background pipeline code. But it's been a while, so I could be mistaken. So Shyam, please feel free to weigh in there.

**Bill:** But that's not good either.

**Shyam:** Yes, yeah, you are correct.

**Bill:** You're speculating, right? Not you, but the code is speculating because other code could have been changed that changes the way it gets derived.

**Nate:** Yep, yep. You are correct. If there was modifications, you could definitely end up with some inconsistencies.

**Bill:** But the things you mentioned in the logs—we'd miss those anyway if we don't... if something goes wrong with the process during the pipeline, with this stage, if we created a stage. Right?

**Nate:** Yep. Yeah, if for whatever reason that fault failed or, you know, there's some sort of blip, some sort of disconnect, you know, we would have to come up with a mechanism of reconstructing it anyways. So, yeah.

**Nate:** So Sai, have you looked at the batch job to populate this data? Do you have gap analysis?

**Sai:** Uh, for the batch job, so... not yet, Nate. So I need to look at the batch job.

**Nate:** Okay. So there's a current version of it that obviously will not work for anything outside of on-prem. 

**Sai:** Okay.

**Nate:** Um, so that is in the existing codebase—there's, you know, catch-up functionality, so you can certainly take a look at that. But you'd definitely have to go take a look at what is currently being generated for, I guess, any naming convention that's being used for those artifacts, or any other data points that are not currently exposed through the GitLab API. That would be the gap analysis.

**Sai:** Yeah.

**Bill:** So there's different sources here, that's where the real problem is. So this is a metadata capture, right? And we're trying to capture runtime and source from the same source. When I say source, I'm talking about GitLab, right? That's all about the source. And then there's the implementation, which is in AWS and Argo, right? 

**Nate:** Yes.

**Bill:** So I mean, so I've worked with a lot of metadata in the past, and we'd always go scan the appropriate source, right? So that's the runtime system should be scanned, but that brings up a whole another complexity, right? Scanning AWS to get the information—that's what should happen. But that's a whole another deal. I had to just say that just so I could hear myself say it, because that's the right way to do it. Okay. Well, okay, so we need to do more analysis. Sai, are you understanding what we're talking about—the issues and stuff? Yeah?

**Sai:** Yes, yes. Yeah, I'm making a note of that.

**Bill:** Because if we miss, if we somehow fail—and I would say the failure during... well, let me ask the question: the failure during the run, the pipeline run, is that less of a chance now? Is that much more rare than it was on-prem?

**Nate:** So it kind of depends on what you're going to do with the database. So in today's world, you're still logging to the SI database, which was done purposefully. 

**Bill:** Yep.

**Nate:** Right? So if you're going to take this all the way to production, I would think that you're far less likely to have, you know, an interruption to the tracking like you do today. This was really—I mean, that disconnect with AWS was all born out of maintenance that was being done from the database team.

**Bill:** Yeah, okay. That was the only typical issue—the only issue that occurred was because of some maintenance or doing a switchover or whatever, right?

**Nate:** Right. So that's definitely where that focus came from for disconnecting it. And there was some network volatility in that timeframe as well. So at the end of the day, there was, you know, whether that was caused by, again, something that was being tweaked in, you know, the load balancers, or something that was, you know, patching was occurring, right? So, you know, patching for the Linux boxes. I mean, in this particular instance, that should certainly be mitigated by you're now effectively inside of the same network, right? So you shouldn't have the network hop blips that we would have had. Patching is still a problem, but in a different way, right? It would be our own internal patching. If you're doing a deployment of the service, you know, are you going to truly have, you know, a rolling deployment so that you're not interrupted? So I think the volume got turned way down by AWS, minus the database. Just what I'm trying to say.

**Bill:** Yeah. So if we go that route, then it's much more rare. It still can happen because we don't want this process to get in the way of the deployment. But we want the... how long are the logs available? The pipeline logs?

**Nate:** So Abdullah, do you happen to remember? I think at some point Dev Tools was talking about cleaning stuff up. Was that like three years? Bill, if you're talking, you're on mute.

**Abdullah:** Uh, sorry Nate, can you repeat that? Sorry.

**Nate:** No problem. So at one point in time, Dev Tools was coming back to us about information cleanup in GitLab, and pipelines was part of that, right? And do you happen to remember offhand how long pipelines stick out there?

**Abdullah:** I have to ask. Let me ask our admin and get back to you on that. I remember he said it stayed there, but I need to double-check. I'll double-check and just post it in this chat. So how long is the history of it, right? How long they keep the artifacts?

**Nate:** Yeah, how long the...

**Abdullah:** Oh, it's controllable by us, which Nate, right? In pipelines.

**Nate:** The GitLab pipeline... so the pipeline metadata itself.

**Abdullah:** The pipeline metadata. Okay, I need to check on that. I'll check with them and then post the update here.

**Nate:** Awesome, thanks.

**Sai:** I'm guessing that for the job artifacts, maybe 30 days by default, I guess. I'm just guessing.
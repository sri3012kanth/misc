# Meeting Transcription: REST & JMS Apps Analysis (`AUDIO-2026-12-03-22-37-01.m4a`)

**Raghav:** ...thing to say, yeah. Sai, if you look at the chat, right? I pasted one similar story. So this is data for Catering. 

**Sai:** Mhm.

**Raghav:** So for them, right? So only for REST and JMS apps, right? 

**Sai:** Mhm.

**Raghav:** It is missing artifact data, stage logs. So let's say whenever any pipeline fails, right, they are unable to get the error logs. So these three issues they mentioned in the story. So when I did analysis, right, this is happening only for REST and JMS. Since Sidecar is having same on-prem code, right? 

**Sai:** Okay.

**Raghav:** So it is having `/deployment` endpoint. So it won't—I mean, the data won't be missing for batch jobs. Only for REST and JMS, the data is missing. So for that, right, when I did some initial analysis, I raised one MR, Sai. Once you have some time, right, just run it through Kiro once—that MR and whatever gaps you identified, right? 

**Sai:** Mhm.

**Raghav:** Through on-prem and AWS. So most of the things will be fixed. I mean, if you look at this MR, right, all the things are done through pipeline code. So we have one `/log-entry` endpoint, so which will be inserting all the logs. Let's say we are having multiple stages, right? 

**Sai:** Okay.

**Raghav:** So each stage logs we will be inserting through `/log-entry` endpoint. So I raised an MR already. I just pasted in the chat, Sai. Once you have some time, right, just cross-verify both approaches. I mean, if this is fixed, right, then we don't need to create new table or we don't need to implement a new endpoint. So for GitOps stage deployments also, right? So it is not holding the deployed version, right? That's also there in both Crewe and Catering. 

**Sai:** Yes.

**Raghav:** So for that also, if you open that MR, right, in the GitOps stage, I made few changes. I mean, that will be inserting the whatever artifact deployed, right? So it will update through that `/log-entry` endpoint itself.

**Sai:** Okay.

**Raghav:** So, I mean, so before creating this tables, right, just compare both the things and whatever coming is efficient, right, you can follow that approach, Sai. So, but as when I did this analysis for Catering, right, I could see this is happening only for REST and JMS apps. 

**Sai:** Okay.

**Raghav:** So for batch jobs, it won't cause any issues because same code `/deployment` endpoint will be there for batch jobs. So it won't cause any issues for batch jobs, I mean, as per my understanding. You can just cross-verify once, Sai.

**Sai:** Yeah, yeah, sure, sure, Raghav. So I'll check your MR and compare both these things. So...
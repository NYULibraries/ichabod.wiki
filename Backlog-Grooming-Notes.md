## 9/3/14

Considering current availability and work pattern of developers, we discussed switching from Scrum to a different type of agile management that maybe counts as "Kanban" [1].This would mean less focus on sprint planning, and more freedom to pick off user stories as project members are available. We would continue to have regular scrum meetings.

Carol mentioned that Alberto is back from Hydra camp and might be able to take on a user story after a few weeks. 

We agreed that any story that begins with "As a developer" should be changed from a Feature-type story to a Chore. 

Daniel mentioned that Carolina is leaving NYU, so we reassigned her active story to Barnaby and Scot: "As a GIS cataloger I want to be able to log in so that I can create/update/delete metadata for GIS records."[2] We added a new task to add Daniel and Carol as 'GIS catalogers' so they could test and accept the ability to log-in in through this designated role.

We moved two stories from the freezer to the backlog. 

We discussed the need for consistent behavior of hyperlinks. E.g., when you click on Rosy the Riveter collection link, should it redirect search within Ichabod, or take you to the collection description page in Drupal? (cf. [3])

Carol volunteered for the Grouper workflow chore  

We discussed whether we need a chore for an API document that can be read by a developer. E.g., how to get data out of Ichabod and into Primo. (In addition to the chore for actually implementing the API?)

[1] http://en.wikipedia.org/wiki/Kanban_(development)

[2] https://www.pivotaltracker.com/story/show/70441694

[3] https://www.pivotaltracker.com/story/show/78290270

## 8/13/14

We're still focused on getting a beta environment set up and adding more collections. We have pretty much the user stories we need for the beta instance (tagged 'beta release', e.g., [2]). For added collections, we defrosted and assigned acceptance criteria for stories on web archives [3] and research guides [4], and confirmed that Kate is still working on the FDA NGO story [5]. 

Daniel said he still wants to collect more user stories for web archives. We have several good ones in PivotalTracker, but all were all submitted by the Avery Fisher Center. He said he would reach out to Nancy Cricco, Tim Johnson, and Chela Weber, and ask them to review the current stories (tagged "Websites" in PivotalTracker) and submit others if and as needed.  [BTW, one thing that becomes more obvious when the Avery Fisher stories are viewed side-by-side, is their desire to have all composer names indexed in Ichabod, but have Ichabod link back only to the collection-level page in archive.org (e.g., [6] and [7]). This adds a certain complexity that needs to be considered by Ichabod developers, namely, as one story suggests: "As a curator of an NYU Library web archive, I want an automated mechanism that will update the BobCat database whenever a new named entity is added to the archive landing page, so that, e.g., a BobCat author search for an added personal name will include the web archive landing page in the search result" [8].]

For the collection stories that we just brought in, we wanted to be sure that sufficient metadata were already available for harvesting, and that we wouldn't need to rely on full text indexing. E.g., is there something there that maps to NYU-Core 'type' or language? In the acceptance criteria, though, we ended up just specifying the the creator name element for websites, and the title element for research guides.

Daniel expressed his concern about consistent application of value vocabularies for the 'type' element, and wondered if we should be using registered terms from the Open Metadata Registry. [He was thinking about the linked data RDA vocabularies for content, media, and carrier [9,10,11] but perhaps DCMI 'type' values [12] are granular enough?]

We discussed our assumption (i.e,. as our 'minimum viable product') that Ichabod's contents will be piped into the Books and More tab. But Scot mentioned recent a Finding Aids Portal user story from Chela, namely, "I want to limit to digital format so I can work from home," and we recognize that this is hard to achieve in Primo, i.e., our current Books & More tab. So here's a compelling case for a dedicated discovery portal for digital collections, especially if it allows us to assign multiple types to individual resources, e.g., 'digital object' *and* 'finding aid', and avoids the dedup/merging that can interfere with filtering and faceting by type. Carol mentioned that there is already an issue in Primo with AWDL digital texts conflating with their physical counterparts, and not being discoverable by type. Scot mentioned that Allen is trying to avoid a similar problem with MARCit by assigning SFX e-journals a unique resource type.  Ichabod does not impose a single resource type (and does not apply dedud/merge) so one could assign as many terms as needed. 

We agreed that we still want to hold an "Ichabod Product Workshop", but it needs to be rescheduled.

Carol mentioned that AWDL is currently managed in Aleph, and might better be managed in Ichabod (for reasons mentioned above, i.e,. to avoid mutually exclusive type assignment and dedup/merge as it gets piped into Primo). 

That raised the question of why and when KARMS considers Aleph the metadata repository of choice.   Daniel suggested three main criteria:

* Authority control (e.g., for consistency of access points and thesaural browsing)

* Inventory control (e.g., for status-tracking physical items)

* Fiscal control (e.g., for submitting orders, managing budgets, tracking invoices)

How do these roles relate to Ichabod? Aleph is currently our best bet for authority control. In the long term, though, we we need something scalable across multiple repositories. [And work's being done in the Hydra community to support a broader solution, e.g., the "Question Authority" Ruby gem [13].) Aleph Inventory control is primarily used for physical collections, so most likely not a factor for digital collections in Ichabod. I doubt we'd want or need to reproduce fiscal control outside of Aleph, so certain kinds of e-book collections, e.g., Academic Press titles, that require title-by-title invoicing will likely continue in Aleph, and, therefore, their descriptive metadata will likewise continue to be stored in Aleph (versus, say, Ichabod).]

[For easier future reference, I'm also posting my notes on the github wiki [14]].

Daniel

[1] http://guide.agilealliance.org/guide/backlog-grooming.html  
[2] https://www.pivotaltracker.com/story/show/73890534  
[3] https://www.pivotaltracker.com/story/show/67578010  
[4] https://www.pivotaltracker.com/story/show/67209752   
[5] https://www.pivotaltracker.com/story/show/73888330  
[6] https://www.pivotaltracker.com/story/show/67578010  
[7] https://www.pivotaltracker.com/story/show/68319844  
[8] https://www.pivotaltracker.com/story/show/68322322  
[9] http://metadataregistry.org/concept/list/page/1/vocabulary_id/45.html  
[10] http://metadataregistry.org/concept/list/vocabulary_id/46.html  
[11] http://metadataregistry.org/concept/list/vocabulary_id/37.html  
[12] http://dublincore.org/documents/2012/06/14/dcmi-terms/?v=elements#H7  
[13] https://github.com/projecthydra-labs/questioning_authority  
[14] https://github.com/NYULibraries/ichabod/wiki/Backlog-Grooming-Notes  


## 8/1/14

We prepared for the Sprint Planning meeting on Thursday by pulling new stories from the icebox into the backlog and formulating acceptance criteria. As mentioned in my previous set of notes, the priorities right now are setting up the production beta instance and getting more collections indexed (starting with NGO PDFs and Rosy the Riveter).

We reminded ourselves that we're still assuming that Ichabod metadata will find their way into Primo. But that'a future user story.[1]

We created a new user story about CRUD permissions management [2], but left it in the icebox. We reminded ourselves that Grouper is appealing because it provides a a UI and is portable (e.g., not just tied to Fedora, can also be used with R*).

Scot mentioned that he, Barnaby, and Corey would be discussing the Ichabod technology stack on Thursday.

We discussed SSL certificates and that Ryan should be able to request as many as needed from University ITS.

We talked about the Production Solr story [3] and whether we'd want to use DLTS's ITS-hosted Solr server or WebSolr, or something else.

Scot volunteered to add 'tasks' to the newly-defrosted user stories.

I think that's pretty much it, other than what's captured in PivotalTracker. Hope it's helpful. Let me know if you have questions.

[1] https://www.pivotaltracker.com/story/show/66549904  
[2] https://www.pivotaltracker.com/story/show/75974276  
[3] https://www.pivotaltracker.com/story/show/73890768  


## 7/23/14

We noted that several Ichabod members are tied up with Primo upgrades and not able to re-engage with Ichabod until Tuesday.

We determined that all Current stories have been assigned complexity points and owners in PivotalTracker.

We discussed and changed the label “metadata remediation” to “metadata CRUD”, since that seems a more accurate description of what’s involved. Remediation will come later as we explore tools like Open Refine.

We discussed the story about adding new elements to NYU Core [1], noting that the goal is to get all of the ‘touch points’ into one place (vs. six?) in the Ichabod stack, and thereby make extensions easier to implement.

We discussed the story about filtering on multiple collection facet values [2] and noted that this is more about Boolean intersections than unions, so possibly less complex to implement.

We discussed the idea of a 1.5 hour session to look at Ichabod from a higher-level perspective, share ideas, assumptions, interests, as we move forward. (Scot mentioned this in today's scrum.) For example, to what extent is Ichabod to be a publishing platform, a discovery portal, and/or a metadata remediation tool? What does the minimal viable product look like? Scot will schedule a meeting time.

- Daniel

[1] https://www.pivotaltracker.com/story/show/71678786  
[2] https://www.pivotaltracker.com/story/show/71324512  

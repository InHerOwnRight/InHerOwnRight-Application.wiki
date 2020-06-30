# Weekly Meeting (2020-06-30 - W27)

## Budget status
Remaining: 10 hrs

## Accomplished since last meeting
- Spotlight:
  - fixed thumbnail/masthead uploads
  - worked on associating records correctly with exhibits
  - worked on error with the date range facet
- Collection updates
- Investigated contributor behavior in Drexel records
- Corrected bug in Contributing Institution
- Indexed local identifier & added indentifier to search bar drop down
- Worked on automating the OAI harvest process

## Goals prior to next meeting, blockers
- Complete Spotlight cleanup
- Finish  automating OAI import

## Forward-looking Questions

## Anything else?
- We are closed this Friday for 4th of July

## Next Meeting
- 7/7/20 at 3:30pm ET

# Weekly Meeting (2020-06-23 - W26)

## Budget status
Remaining: 33 hrs

## Accomplished since last meeting
- Spotlight:
  - worked on fixing thumbnail/masthead uploads 
  - worked on error with the date range facet
- Finished configuring Postmark for email

## Goals prior to next meeting, blockers
- Complete Spotlight cleanup

## Forward-looking Questions

## Anything else?
- How attached are we to continuing to use Docker?

## Next Meeting
- 6/30 at 3:30pm ET

# Weekly Meeting (2020-06-02 - W23)

## Budget status
Remaining: 50 hrs (if budget is 65k)

## Accomplished since last meeting
- Spotlight: removed permission errors on staging and working on updating to be compatible with Blacklight 7.8
- Blacklight Maps: updating to new release that is compatible with Blacklight 7.8

## Goals prior to next meeting, blockers
- Complete Spotlight cleanup
- Complete Maps feature and deploy to staging
- Finish configuring Postmark for email

## Forward-looking Questions

## Anything else?
- What is the budget? 65k or 70k?
- Do we have an email yet to use for outgoing emails?

# Weekly Meeting (2020-04-28 - W18)

## Budget status
Remaining: 75 hrs (pessimistic estimate)

## Accomplished since last meeting
- Rapid7 logging added to staging and production servers
- Alter backend to better handle large API requests
- Ongoing work on Spotlight feature
- Ongoing work on Maps feature

## Goals prior to next meeting, blockers
- Complete Spotlight feature and deploy to staging
- Complete Maps feature and deploy to staging
- Deploy image processing feature to staging behind admin Spotlight login 

## Forward-looking Questions

## Anything else?

## Schedule next meeting
Tuesday, 5/5 at 3:30pm ET

# Weekly Meeting (2020-04-14 - W16)

## Budget status
Remaining: 140 hrs (pessimistic estimate)

## Accomplished since last meeting
- Ongoing work on Spotlight feature

## Goals prior to next meeting, blockers
- Complete Spotlight feature and deploy to staging
- Deploy image processing feature to staging behind admin Spotlight login 

## Forward-looking Questions

## Anything else?

## Schedule next meeting
Tuesday, 4/21 at 3:30pm ET

# Weekly Meeting (2019-08-15 - W33)

## Budget status

## Accomplished since last meeting
- All Inbox images in Temple, Drexel and NARA have been processed/uploaded

## Goals prior to next meeting, blockers
- Run import task in staging again and generate list of any remaining missing images
- Discuss using Ryan's machine for image processing to speed it up

## Forward-looking Questions

## Anything else?

## Schedule next meeting
We will schedule a budget meeting when Kat/Margaret know more

## Debrief

# Weekly Meeting (2019-07-30 - W31)
## Budget status
## Accomplished since last meeting

## Goals prior to next meeting, blockers
- Correct nested folders within Swarthmore folder 
- Move Swarthmore Inbox and Archive folders to top of the list
- Process images in Inbox folders

## Anything else?
- Budget discussion after 8/13

## Schedule next meeting
- Thursday 8/8 4pm ET

## Debrief

# Weekly Meeting (2019-05-21 - W21)
## Budget status
## Accomplished since last meeting
- Imported Bates CSV(https://www.pivotaltracker.com/story/show/165726385)
- Processed Bates images and automated the image processing task(https://www.pivotaltracker.com/story/show/165726376)
- Re-imported images on staging, so Margaret/Kat could check for missing a126_b01f18_001 image (https://www.pivotaltracker.com/story/show/163926856)
## Goals prior to next meeting, blockers
- Work out any kinks in collection level record changes
- Search issue (missing on Staging, present on Production): https://www.pivotaltracker.com/story/show/165855983
## Anything else?
- Next Harvest is planned for June 4
## Schedule next meeting
- Ask if we can go less-than-weekly
## Debrief

# Weekly Meeting (2019-05-14 - W20)
## Budget status
## Accomplished since last meeting
- Added scrolling for facets (https://www.pivotaltracker.com/story/show/165548091)
- Corrected bug with "rights" not displaying on HSP2 records (https://www.pivotaltracker.com/story/show/165383455)
## Goals prior to next meeting, blockers
- Re-import images on staging, so Margaret/Kat can check for missing a126_b01f18_001 image (https://www.pivotaltracker.com/story/show/163926856)
- Work out any kinks in collection level record changes
- Import new Bates CSV (https://www.pivotaltracker.com/story/show/165726385) and process related images (https://www.pivotaltracker.com/story/show/165726376)
- Search issue (missing on Staging, present on Production): https://www.pivotaltracker.com/story/show/165855983
- Bates CSV is blocking our ability to estimate how long it will take to import new data in the future
## Anything else?
## Schedule next meeting
- Next week: ask if we can go less-than-weekly
- Next meeting Tuesday 5/21 4pm ET (Ryan in CA, but should be available)
## Debrief

# Weekly Meeting (2019-05-07 - W19)
## Budget status
## Accomplished since last meeting
- Collection-level changes now on staging for review (https://www.pivotaltracker.com/story/show/164775882)
- Changed "location" to "place" - already accepted (https://www.pivotaltracker.com/story/show/165548279)
- Added estimate for adding a scrollbar on the subject facet (https://www.pivotaltracker.com/story/show/165548091)
## Goals prior to next meeting, blockers
- Re-import images on staging, so Margaret/Kat can check for missing a126_b01f18_001 image (https://www.pivotaltracker.com/story/show/163926856)
- Work out any kinks in collection level record changes
- Import new Bates CSV (https://www.pivotaltracker.com/story/show/165726385) and process related images (https://www.pivotaltracker.com/story/show/165726376)
- Rights field not appearing on HSP records (from csv) (search "Logan") (https://www.pivotaltracker.com/story/show/165383455)
- Search issue (missing on Staging, present on Production): https://www.pivotaltracker.com/story/show/165855983
- Bates CSV is blocking our ability to estimate how long it will take to import new data in the future
## Anything else?
## Schedule next meeting
- Tuesday 5/14 at 4pm
## Debrief
- They have alternate image(s) for the collection. They'll wait to see what we have and possibly suggest it
- Want to start scoping the next project
- Added "Rights field not appearing..." to goals prior to next meeting
- Added "Search issue (missing on Staging, present on Production)" to goals prior to next meeting
- "Harvest schedule": blocked by Bates CSV
  - CSV & image import process should be idempotent & automated. If there are errors, we should be able to fix and run again
  - Do we have time remaining to handle this into September
  - This will help them understand how they're spending NEH money
  - OAI data is fully automated already, but the images will still be in the "inbox" folders on S3
    - The image conversion should be the same as the CSV image conversion process
  - I feel like we need to get this very automated so that it's 30 mins or less for each pull of (all oai) + (1 csv)
  - Margaret suggests that the NEH budget could finalize/streamline the automation of new data (e.g. everything but the web interface)
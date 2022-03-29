# In Her Own Right project


## Documentation 

<p style="text-align: right">
<strong>Documentation compiled by</strong>:  
Margaret Graham, Drexel University, College of Medicine |   
Lindsay Van Tine, In Her Own Right</p>


<p style="text-align: right">
<strong>Date</strong>: March 2022</p>


<p style="text-align: right">
<em>A PACSCL-sponsored project</em></p>

## 


# Introduction

This document details a portion of the processes for managing the In Her Own Right application and its content. This is the public version of the documentation; in places spreadsheets are indicated without links. A project team version of the documentation has full account information and access to those spreadsheets that could not be made public. 

This documentation is also available on the wiki of the project’s GitHub repository. 


# Project Working Documents



* Spreadsheets for ingest - see[ FINAL CSVs for website folder](https://drive.google.com/drive/u/1/folders/1UPpp1U2uYmN70t-KofvNf_5b205cCFdi) in the InHOR main folder.
    * [FINAL Repositories for ingest](https://docs.google.com/spreadsheets/d/16KfF715eC28zC5hGLN-X59uiUyjrnYoHn2qzi85oxVY/edit#gid=591456405) - Canonical list of all participating repositories and tracks repository AWS folder names and OAI, CSV, and Image import task names.
        * See “Read Me” tab for crucial instructions and "Workflow for adding and ingesting from new repositories" section below.
        * Do not change established list! Only exception = add additional repositories as needed
    * [FINAL Collection Names for ingest](https://docs.google.com/spreadsheets/d/1x_18CwT0MBmn_oMBsotu-MYfKKgmnHatWwrc25INKIY/edit?usp=sharing) - Used for controlling collection names and their originating repository. See “Read Me” tab for crucial instructions and “Collection names" section below for full explanation of fields and workflow for editing, uploading, and troubleshooting
    * [FINAL Collection Descriptions for ingest](https://docs.google.com/spreadsheets/d/17aC4d8U0uBQMRTWB6MgeFM0lpMCWrwheu4cT60YJj58/edit?usp=sharing)<span style="text-decoration:underline;"> </span> - _see “Read Me” tab for crucial instructions and "Collection descriptions" section below for full explanation of fields and workflow for editing, uploading, and troubleshooting_
* [Site map](https://docs.google.com/document/d/1lWe3iqHHXNZ0WNPybZH22InI3c44hUgFr_AZdA3ML0A/edit?usp=sharing) -- updated March 2022
* [Workflow for project participants](https://docs.google.com/document/d/1_v3gWrc4NY0LrGLdoYhlDQbe_e-qeEGnkATVXKti0P8/edit?usp=sharing)
* [Digital file guidelines and standards](https://docs.google.com/document/d/1yCoYTcOSmnpByRctwKKDPA01fFtGzpVK8gKh1oM3FPw/edit#heading=h.g2ippsgiuogh)
* [Final CSVs for ingests](https://drive.google.com/drive/folders/1UPpp1U2uYmN70t-KofvNf_5b205cCFdi?usp=sharing)
* [Metadata guidelines](https://docs.google.com/document/d/1RLbwdUrgIH-3YeZwhCxYSC5c4ll8q6-0_N99VwgpjEU/edit)


# DOCUMENTATION 


## Content Management and Additions


### Processing images on AWS



1. First, check that the images have been uploaded to the correct folder on S3 by the institutional contributor.
    1. Sign in at the main page [https://460822237672.signin.aws.amazon.com/console](https://460822237672.signin.aws.amazon.com/console), click S3 under the Services menu, then go to pacscl-production > images > (institutional folder) > inbox
        1. See "S3 folder structure" diagram below for detailed map of folders and subfolders
        2. Confirm images are set to “public”
    2. If the images are uploaded, the file names look good, and they are set to "public," you can proceed with processing.
2. Process images via InHOR website
    3. Log in to the InHOR website using your admin credentials
    4. Click on your username in the top right corner to view the Site Administration dropdown menu.
    5. Click on "Manage images" and you will see two buttons, "Process images" and "Records with missing images."
    6. Click "Process images" to process all images in Inboxes on S3.
        3. Note: The button affects every free file in every Inbox, so if there’s anything you don’t want processed then create a temp folder inside the Inbox and move it there (the process doesn’t affect subfolders)
    7. The "Process images" button will convert each uploaded reference image into two distinct files, an appropriately-sized .png image for use in the item record, and a .png thumbnail image for use in search results.
    * The original uploaded image will automatically be moved to the Archive folder in its original format
    * The two derivative images will be moved to the main institutional folder on S3 where they are ready to be matched with the record identifier. 


##### S3 folder structure



* pacscl-production
    * images
        * Institution A
            * Inbox 
            * Archive (directories hold original tif files)
                * Pilot Archive (if applicable)
                * CLIR Archive (if applicable)
                * NEH Archive (if applicable)
            * Failed Inbox
            * Derivative files listed directly at this level
        * Institution B
            * (as above)
    * inbox (no longer in use)
    * inbox_lg (no longer in use)
    * inbox_processed (no longer in use)


##### Failed images



* Images over 300 MB will fail to be processed.
* Images that failed to process will be listed under "Failed Images" on the Manage images page: [http://inherownright.org/process_images](http://inherownright.org/process_images)
* Image will be moved to “Failed Inbox” folder, and system will automatically attempt to re-process next time "Process images" button is pressed.
    * To prevent repeated failures, note cause in error message, take action indicated under "Action," re-upload new file to Inbox, and either delete file in "Failed Inbox" or move it to the "Archive" folder.
    * A non-exact match can cause an error.
* 

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "See Troubleshooting missing images below for additional tips"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[See Troubleshooting missing images below for additional tips](#heading=h.g4tfmmmym2ql)


### Harvesting Content


#### OAI harvest

As of November 2021, OAI ingest is set up and functional for six repositories: Temple University, Drexel University, Bryn Mawr College, Haverford College, Swarthmore - Friends, and Swarthmore - Peace. Repository information will change over time and should be confirmed before an OAI harvest is run.

_Note difference in fields used for geographic location: **dc:coverage** is used in OAI harvest and **dc:spacial **(sic) is used in csv._


##### OAI Ingest Process



1. Confirm that reference images for the records you want to harvest are uploaded and processed on S3 (see "Processing images on AWS" section above)
2. Log in to inherownright.org using an admin account
3. In the top right corner, mouse over the user name to see the dropdown admin menu
4. Click on "Harvest OAI data"
    1. Direct link is: http://inherownright.org/oai_harvests
5. Choose institution name from "Select Institution" dropdown menu
6. Click "Import OAI" button
7. Status messages are shown in the browser window; refresh for status updates
    2. Note that the harvest process can take some time depending on the number of records. 
        1. For reference, in March 2022, an OAI ingest took ~15:00 to run 170 records.
    3. Status messages
        2. Top of browser: New OAI harvest in progress; refresh page to update status below.
        3. Importing metadata
        4. Importing images from S3
        5. Re-indexing records
        6. Harvest complete 
8. If the harvest is successful, you can view the resulting records by clicking the "View Records" link
9. If you do not see the expected records see 

<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Common Troubleshooting"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Common Troubleshooting](#heading=h.4itmjye3zc6a) below
10. Conduct quality check - see Quality Control section below

Notes for manual, back-end OAI harvest (not through website admin GUI):



* Upon re-import, images usually need to be re-matched
* Upon re-import, re-indexing usually has to happen to get facets working
* Upon re-import, may have to run collection matching script again to match item-level records to collection-level records, but shouldn’t have to re-upload a new csv, just use what is already uploaded


##### New OAI repository

Setting up OAI ingest for a new repository may be fairly time-intensive, because it will include "mapping" the metadata, adding code for the ingest, and troubleshooting. If there are a limited number of records to ingest, it may be simpler to set up ingest via CSV. See the "Workflow for adding and ingesting new repositories" section below for more information. 

Code regulating OAI harvest in application:



* Import raw XML metadata:
    * https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/lib/tasks/import_metadata.rake
    * [https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/app/helpers/oai_harvest_helper.rb](https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/app/helpers/oai_harvest_helper.rb) 
* Import images & assign to record:
    * [https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/lib/tasks/import_images.rake ](https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/lib/tasks/import_images.rake)
* Create/update records and associated tags ('identifiers', 'creators', etc) from the raw metadata:
    * [https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/app/models/record.rb](https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/app/models/record.rb) 


#### CSV Harvest

Institutions that do not have OAI-PMH capability create their metadata using our metadata template:



* 
    * Instructions are located in the second tab, along with a link to the 

**Note on Formatting:** Conversions from Google Sheets to Excel files to CSV files are known to cause formatting issues, particularly in the case of special characters and date formats. If contributors are creating metadata in Excel and then converting or pasting into a Google Sheet, they should be sure to paste as plain text and check formatting. The InHOR team member should also check formatting during the QC process, and should save as a CSV directly from Google Sheets and then upload the CSV directly to the website without intermediate steps in Excel, as outlined below.

**Note on Transcriptions: **If the institution has created transcriptions for the items in their metadata template, they will be located in a separate full text template spreadsheet located in the nested "CSV Spreadsheets for Participants" Google Drive folders for the NEH and CLIR phases of the project (sample here: ). The institution may have indicated the presence of a transcription with a "Y" or "N" in the transcription column (Column Q) of the InHOR metadata template. If Column Q is filled with "N", delete them and proceed as below. If Column Q is blank, leave it and proceed as below. If Column Q contains "Y" for any record, you will need to go to the full text template, locate the appropriate transcription for that record and copy it into Column Q, first deleting the "Y." When the CSV is uploaded, any text in Column Q will be placed in a second "Description" field that will appear in the front-end record. This is why it is important to delete "Y" or "N," as they will otherwise appear in the description field of the record. For more on full-text transcriptions, see the "Transcription" section below.

Once the institution's metadata template is complete and QC'd, and the images corresponding to the records have been uploaded to S3 and processed (See "Processing Images on AWS" section above), you can begin the CSV ingest process.

**CSV Ingest Process**



1. Process reference images on AWS (see "Processing images on AWS" section)
2. Prepare the spreadsheet for upload and download as a CSV
    1. Duplicate the first sheet (titled "DIGITAL OBJECT METADATA") and re-name the copy to "for upload YYYYMMDD." [When this subsheet is downloaded as a CSV, it will display the Google Sheet name and then the subsheet name].
    2. In the new "for upload" sheet, delete rows 1-6 and row 8.
    3. Select all cells and clear formatting. Clear notes on column header cells.
    4. Download the sheet as a CSV, accepting the default naming (which will consist of the Google Sheet name that includes the institution name and the subsheet name that includes the upload date).
    5. Note on formatting: The downloaded CSV should not be opened and re-saved or edited further in Excel before upload to the website, as this may cause formatting issues. 
3. Upload the CSV on the InHOR website
    6. Log in to inherownright.org using an admin account
    7. In the top right corner, mouse over the user name to see the dropdown admin menu
    8. Click on "Harvest CSV data"
    9. Direct link is: http://inherownright.org/csv_harvests
    10. Use the "Choose File" button to select the CSV downloaded from Google Sheets
    11. Click the "Import CSV" button. You can refresh the browser to monitor progress.
    12. Status messages
        1. Top of browser: New OAI harvest in progress; refresh page to update status below.
        2. Importing metadata
        3. Importing images from S3
        4. Re-indexing records
        5. Harvest complete 
    13. Note that the harvest process can take some time depending on the number of records. 
    14. For reference, in March 2022, an OAI ingest took ~15:00 to run 170 records.
    15. If there is an upload error, an error message will display. The most common upload error is caused by the "contributing repository" name in column C not matching exactly the name in column C of the [FINAL Repositories for ingest](https://docs.google.com/spreadsheets/u/0/d/16KfF715eC28zC5hGLN-X59uiUyjrnYoHn2qzi85oxVY/edit)  spreadsheet.
    16. If the upload is successful, you can view the resulting records by clicking the "View Records" link
4. Tracking CSV harvests
    17. A log of CSV uploads with time and date stamps is maintained on the http://inherownright.org/csv_harvests page, and you can see and download the CSVs that were uploaded by clicking on the "View CSV" link.
    18. **The final, corrected CSVs uploaded to the website are also collected in [this Google Drive folder](https://drive.google.com/drive/folders/1UPpp1U2uYmN70t-KofvNf_5b205cCFdi?usp=sharing) as well as an S3 folder here:** s3://pacscl-production/csv_uploads/
    19. Upload the final, corrected CSV to
        6. [this Google Drive folder](https://drive.google.com/drive/folders/1UPpp1U2uYmN70t-KofvNf_5b205cCFdi?usp=sharing)
        7. AWS S3 folder here: s3://pacscl-production/csv_uploads/ 
5. Re-upload of edited CSVs
    20. If errors are found in the records ingested via CSV harvest, you will need to make the appropriate corrections and re-upload. Create a duplicate of the "for upload" subsheet, re-name it with the current date, make the corrections, and save as CSV and re-upload as above.


#### Adding and ingesting content from new repositories



1. Add repository to the [FINAL Repositories for ingest](https://docs.google.com/spreadsheets/u/0/d/16KfF715eC28zC5hGLN-X59uiUyjrnYoHn2qzi85oxVY/edit) spreadsheet by filling in basic information in Columns B-F.
2. Create a new folder in S3 for the repository by logging in using the inhor-admin account and creating new folder ("bucket") under "images." Then add "Inbox" and "Archive" subfolders.
3. Put the name of the new S3 folder in Column G of [FINAL Repositories for ingest](https://docs.google.com/spreadsheets/u/0/d/16KfF715eC28zC5hGLN-X59uiUyjrnYoHn2qzi85oxVY/edit) 
4. There isn't a way to upload/update this sheet in the system via the website admin interface, so it will have to be done on the back end on GitHub.
    1. On the back end, the csv lives here: [https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/lib/documents/csv/repositories/repository_list.csv](https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/lib/documents/csv/repositories/repository_list.csv)
5. The new S3 folders will then need to be hard-coded on the back end to associate them with the repository and set up the import and record-creation tasks:
    2. [https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/lib/tasks/import_images.rake](https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/lib/tasks/import_images.rake) 
    3. [https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/app/helpers/csv_harvest_helper.rb](https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/app/helpers/csv_harvest_helper.rb) 
    4. [https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/lib/tasks/create_repositories.rake](https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/lib/tasks/create_repositories.rake) 
6. Create an S3 user account for the new repository so they can upload images.
    5. _If there won't be many images, it may be more time-effective to simply set up a shared Google Drive folder and then upload the images to S3 yourself._
7. If records from the new repository will be ingested via CSV, create a dedicated [metadata template](https://docs.google.com/spreadsheets/u/0/d/1JzuL7zPskE5abhfItzgKVE4tSomIr9MYsd_-XT8duOQ/edit) and [full text template](https://docs.google.com/spreadsheets/d/1HwXeo5udy7xKqn21IAoCU0H1LgP3aS7HKNuW448MXqI/edit?usp=sharing) (if applicable) for the repository, and follow the CSV harvest instructions above to process and ingest.
8. If records from the new repository will be ingested via OAI, it will likely require developer assistance to troubleshoot and finalize metadata mapping and import parameters for new OAI call.


### Maintaining repository name list

Do not alter the [FINAL Repositories for ingest](https://docs.google.com/spreadsheets/u/0/d/16KfF715eC28zC5hGLN-X59uiUyjrnYoHn2qzi85oxVY/edit) spreadsheet except to add a new repository or correct an error. After any changes, new sheet will need to be uploaded on back end of application.


### Collection names

Collection names are maintained in the spreadsheet titled _FINAL Collection Names for ingest._ 



* **Column A, the institution name, must match exactly with the full institution name in Column C of the [FINAL Repositories for ingest](https://docs.google.com/spreadsheets/u/0/d/16KfF715eC28zC5hGLN-X59uiUyjrnYoHn2qzi85oxVY/edit) sheet.**
* Column B indicates whether the records in the collection are harvested via OAI or CSV. If the collection has only a collection-level record (collection description), Column B will say "CSV (collection description)."
* Column C, "Collection name (detailed)", is what will display in the item-level record. **It must match exactly with the collection name in the dc:relation or IsPartOf field of the item record.**
    * If it is not an exact match, and the item-level records are ingested via CSV, you can change either the "IsPartOf" field in the metadata template or Column C of the the Collection Names csv to make an exact match, depending on which is wrong
        * Previous issues have included things like slightly different wording or word order, location of numeric codes and strings, punctuation, spacing, etc.
    * If it is not an exact match, the item-level records are ingested via OAI, and Column C of the Collection Names csv is incorrect, change it.
    * If it is not an exact match, the item-level records are ingested via OAI, and Column C of the Collection Names csv <span style="text-decoration:underline;">is correct</span> (in that there is an error in dc:relation field on the record level, or, more likely, the name in the dc:relation field is not what we want to display on the front end of our InHOR record), you will need to identify the issue and notify Ryan so he can tweak the matching protocol.
        * Known issues that have already been accounted for include urls at the end of Trico collection names ingested via OAI
* Column D, "Collection name (clean)", is what appears in the search results faceting sidebar under "Collection." This is usually a shorter version of the collection name without numbers/codes

To add or update collection names in the InHOR system:



1. Add to or edit the [FINAL Collection Names for ingest](https://docs.google.com/spreadsheets/d/1x_18CwT0MBmn_oMBsotu-MYfKKgmnHatWwrc25INKIY/edit?usp=sharing)  spreadsheet and download the updated sheet as a csv
2. Log in to inherownright.org using an admin account
3. In the top right corner, mouse over the user name to see the dropdown admin menu
4. Click on "Import collection titles"
5. Direct link is: [http://inherownright.org/import_pacscl_collections](http://inherownright.org/import_pacscl_collections)
6. Click "Choose file," select the csv you downloaded, and click "Import CSV"
7. Once imported, all records in database may have to be re-indexed to incorporate matching changes. This can only be done on Ryan's end, so you'll need to send a request on Pivotal, via email, or via text.
8. You can check to see whether the collection names are matching and thus linking up properly with the collection-level records and with the item-level records by seeing if the "Collection name (detailed)" is showing a link on the "Import collection titles" page.
    1. This link should link to the collection-level record, which should in turn have a link to "View items from the [Name of collection] collection" in the final "Digital materials" field. This link should lead display search results for all records in the collection. 
    2. Each item-level record should also link out to these search results from the "(explore contents)" link after the collection name in the "Collection" field

Code regulating collection titles in application:



* Uploaded CSV: [https://github.com/InHerOwnRight/InHerOwnRight-Application/tree/master/uploads/pacscl_collections](https://github.com/InHerOwnRight/InHerOwnRight-Application/tree/master/uploads/pacscl_collections) 
* Collection import helper: [https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/app/helpers/import_pacscl_collections_helper.rb](https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/app/helpers/import_pacscl_collections_helper.rb) 
* Collection matching model: [https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/app/models/pacscl_collection.rb](https://github.com/InHerOwnRight/InHerOwnRight-Application/blob/master/app/models/pacscl_collection.rb) 


### Collection-level records

The system holds collection-level records for the related physical collections most of the digital records, with the exception of some one-off aggregation records (e.g. Abby Hopper Gibbons diary at Port Washington Public Library). Additional collection-level records exist for related collections that do not have digital records in the system. Collection records can be added or updated using the csv workflow below.

As of January 2022 there are 122 collection-level records in the system.

Collection-level records are maintained here in the spreadsheet: _FINAL Collection Descriptions for ingest _



* **Column A, "Contributing Repository," must match exactly with the full institution name in Column C of the [FINAL Repositories for ingest](https://docs.google.com/spreadsheets/u/0/d/16KfF715eC28zC5hGLN-X59uiUyjrnYoHn2qzi85oxVY/edit) sheet.**
* Column B indicates the phase in which the records were digitized. This is not used on back end, but can stay in csv when it is uploaded to website.
* **Column C, "Collection Title," must match exactly with Column C, "Collection name (detailed)" in [FINAL Collection Descriptions for ingest](https://docs.google.com/spreadsheets/u/0/d/17aC4d8U0uBQMRTWB6MgeFM0lpMCWrwheu4cT60YJj58/edit) AND with collection name in dc:relation or IsPartOf field in item-level record**
* Column H, "Identifier/Collection Number," MUST have a value (cannot be blank). The value must be a unique identifier that is not repeated in other collection-level records OR item-level records. (Because it must also be unique among item-level records, it is best to assign it an alpha-numeric string. Use the local repository identifier unless there is the possibility of duplication, in which case you can add a prefix or suffix.)
* Collection-level record must have an abstract; add "Additional Description" (Column L) and "Research Interest" (Column M) as available
* Date, Extent, and Finding Aid Link fields will likely come from repository
* If repository has not assigned a Creator or Subjects in the finding aid, add them as appropriate if it will help with access and discovery in InHOR database

To add or update collection-level records in the InHOR system:



1. Add to or edit the [FINAL Collection Descriptions for ingest](https://docs.google.com/spreadsheets/u/0/d/17aC4d8U0uBQMRTWB6MgeFM0lpMCWrwheu4cT60YJj58/edit) spreadsheet (recommend duplicating master sheet and re-naming as "for upload YYYYMMDD" and delete Column N (working troubleshooting/fixes column). Download updated sheet as a csv
2. Log in to inherownright.org using an admin account
3. In the top right corner, mouse over the user name to see the dropdown admin menu
4. Click on "Import Record collections"
5. Direct link is: [http://inherownright.org/import_record_collections](http://inherownright.org/import_record_collections)
6. Click "Choose file," select the csv you downloaded, and click "Import CSV"
9. Once imported, all records in database may have to be re-indexed to incorporate matching changes.


### Transcription

Transcription comes in as a dc:description field. Therefore, on item level pages, transcription is listed as an additional description.

**For CSV upload:**



* If the institution has created transcriptions for the items in their metadata template, they will be located in a separate full text template spreadsheet located in the nested "CSV Spreadsheets for Participants" Google Drive folders for the NEH and CLIR phases of the project (sample here: ).
* The institution may have indicated the presence of a transcription with a "Y" or "N" in the transcription column (Column Q) of the InHOR metadata template. If Column Q is filled with "N", delete it. If Column Q contains "Y" for any record, you will need to go to the full text template, locate the appropriate transcription for that record, and copy it into Column Q, first deleting the "Y."
* If transcription is not appearing correctly, might need “/n” for new line or “/n/n” for new paragraph instead of using return.
* When the CSV is uploaded, any text in Column Q will be placed in a second "Description" field that will appear in the front-end record. This is why it is important to delete "Y" or "N," as they will otherwise appear in the description field of the record.


### Quality Control



* Before harvest
    * Quality Control on item-level records should be conducted by each institution before we harvest into our system via CSV or OAI.
    * For CSV harvests, the project team should also do a full check of the metadata template and return to the partner institution for any corrections or edits before it is harvested.
* After harvest
    * Database check (to confirm that everything is working/intact after a harvest, update, or fix): [InHOR database check (to see if everything is intact/working after a fix or update)](https://docs.google.com/document/u/0/d/1xwvnVLnyGQ50Ujmw__nAnQkFJK8jlhbMLgNxvxv-uXs/edit)
    * For OAI records, can spot-check for systemic issues, but it is most efficient to conduct quality control at scale by pulling all current records via the InHOR API, converting into a tabular dataset, and conducting QC in OpenRefine.
        * Use the following instructions to load into OpenRefine:
    * Recommended QC checks (primarily intended for OAI records that we haven't had access to until ingest; this should all be done in advance of ingest for CSV records):
        * Check date format
        * Check subjects for any obvious format or other errors
        * Check language (must be three character code)
        * Check creator names (and names in subjects where applicable); ensure that they are correct format
        * Spelling errors: Export dataset from OpenRefine, upload to Google Sheets, and run spell-check on description and other non-controlled fields
        * Return QC corrections to institutions to be entered into their own records by sending them CSVs with added columns for each category of correction (see examples from 2020 in spreadsheet titled: _Final QC _[spreadsheets](https://drive.google.com/drive/folders/127gQYJ3-fFbVqKsPmnDjEhPXLKEt2nTG?usp=sharing)). Once the records have been corrected in their DAMS, re-harvest via OAI. 


#### Common Troubleshooting


##### Troubleshooting missing images

When records are harvested via OAI or CSV for the first time, it is fairly common for some to be missing their reference images (thumbnail and record-level). After a harvest, you can do a quick visual check of the records by clicking the "View records" link on the "Harvest OAI data" or "Harvest CSV data" pages. For a more systematic review, use the "Records with missing images" button to generate and download a csv.



* Log in to inherownright.org using an admin account
* In the top right corner, mouse over the user name to see the dropdown admin menu
* Click on "Manage images"
    1. Direct link is: [http://inherownright.org/process_images](http://inherownright.org/process_images)
* Click on "Records with missing images" button to generate and automatically download a csv of all records currently missing images.
    2. Column A is the "id" (randomly-assigned, back-end InHOR identifier), Column B is the "oai_identifier" (name is misleading - it is actually just the local identifier of the record), and Column C is the "slug" (meaning the url for the record - paste the string in this column to the end of [http://inherownright.org/records/](http://inherownright.org/records/) to go to the record)
    3. [Note that 122 of these records are collection-level records and should be disregarded as they are assigned a uniform image through a different process governing collection-level records. These collection-level records are listed here: _Missing images csv - collection-level records_
* Troubleshooting tips:
    4. First check that images is present in main institutional folder on S3
    5. Confirm that the image is set to "public" (If an image is showing a broken image picture, rather than simply being missing, it is not set to "public" on S3.)
        1. Select single image or all images in folder by checking box to left of file name, then click "Actions" and go to the end of the drop-down menu to select "Make public via ACL." If the image or images are already set to public, the next screen will say "The object you've specified already has public read access enabled in the object access control list settings." If this message does not appear, continue by clicking the orange "Make public" button.
    6. Check that file name on S3 matches local identifier in record
        2. Ideally, this will be an exact match. Ryan has tweaked the match parameters to make them more flexible, so trailing suffixes aren't a problem. 
        3. If the incoming local identifier has a "local:" prefix (applicable in oai-harvested records from Drexel and Trico), and/or multiple identifiers are mapped to the local identifier field, this also could be the source of the match problem
    7. Note that dc:coverage is used in OAI harvest and dc:spacial (sic) is used in csv
    8. If records need to be deleted, re-index after deleting


### Use of staging environment

**Staging site:**[ http://pacscl.neomindlabs.com/](http://pacscl.neomindlabs.com/)

**Development site:** [http://home.ryanfindley.com:3000](http://home.ryanfindley.com:3000)



* On Neomind end, they test fixes/new code on staging and then deploy to production site.
    * As of Summer/Fall 2021, Ryan set up faster development site that has replaced staging for this purpose. We have been using the development site rather than the staging site since late August 2021 and due to its greater speed it will likely make sense to continue. 
    * As of MG & LVT conversation 03-08-2021, MG decision is to keep staging for at least another year for sandbox/testing purposes and then re-evaluate. Cost to keep is around $15/month. Note that the staging site has not mirrored production code or content since early December 2021 and therefore should be considered strictly a testing environment.
* By "push to production," Neomind generally means deploying fixes or changes in code to production site, or re-running tested processes. It isn't clear whether updated content has ever simply been mirrored, but this seems to not be the preferred method for sustainability and reproducibility reasons.
* Generally, process on our end for things we can do via admin interface (csv and oai harvests, etc) has been to follow same protocol - test on staging (more recently dev) and then repeat on production.


## Participant instructions

Public facing document: 

**Fuller explanation of workflow **(than what is in official public-facing document above): 



1. **Prepare for harvest/ingest of metadata** to InHOR system
    1. _AI-PMH_ _harvest _- If your institution is OAI-PMH ready, we will ask for your repository’s OAI details near the start of the project and schedule the harvests with your input
    2. _CSV spreadsheet_ _ingest_ - if your system is not OAI-PMH ready, use the CSV spreadsheet in Google Drive to add your metadata according to the project template
        1. Each repository using CSV ingest has its own CSV sheet. If this applies to your repository, you should have been sent a link to access it; if not, contact inhor@pacscl.org
    3. _Supplemental data ingest_
        2. A separate CSV sheet is available for transcription ingest. Please contact inhor@pacscl.org if your repository has transcriptions available for your materials.
1. **Prepare a single master image file** per metadata record/digital object
    4. Reminder: We’ll utilize _a <span style="text-decoration:underline;">single</span> master or access file per digital object/metadata record_, which will represent the digital object in the InHOR system. There is no image viewer in the InHOR aggregator system. All digital objects, including multi-page objects, will be represented by a single image file and metadata record on the InHOR website, with each record linking back to its originating repository for full viewing.
    5. File naming matters
        3. Follow your local file naming protocols. If you don’t have a protocol, we can advise. Filenames should have a root portion that identifies the digital object according to your file naming schema, followed by a sequence reflecting the order of the files.
        4. **A portion of the filename of the uploaded master file must contain the corresponding record’s identifier.** If your local filename does not typically include the metadata record identifier you will need to add the identifier(s) to the name of the file(s) being uploaded. This enables the system to match up file and digital object.
2. **Upload the master images** to Amazon S3 for system ingest.
    6. Each institution will have its own account to log in to our Amazon S3 storage system. The login information will be given to the point person. 
        5. The first time the point person (or anyone) logs in, they will be prompted to change the password. After this, InHOR project staff will not have your login password, and it will be held by your institution.
    7. Log in to AWS storage
        6. Sign in at the main page [https://460822237672.signin.aws.amazon.com/console](https://460822237672.signin.aws.amazon.com/console), click S3 under the Services menu, then go to pacscl-production > images > (institutional folder) > inbox
        7. Or, sign in at the images folder [https://s3.console.aws.amazon.com/s3/buckets/pacscl-production/images/?region=us-east-2&tab=overview](https://s3.console.aws.amazon.com/s3/buckets/pacscl-production/images/?region=us-east-2&tab=overview), then go to your institutional folder > inbox
        8. Your access will be limited to a folder for your image files, labeled with your institution’s name. Open by clicking on the folder title. 
    8. Upload the master images to your institution’s folder
        9. Add a single image per record to the inbox
        10. Click upload and a window will open where you can drag files or browse to your local files by clicking “Add files”
        11. Once all files have been added, click “Upload” button in lower left


## Datasets

InHOR data is freely available via API: [http://inherownright.org/spotlight/data/feature/api-access-and-data-sets](http://inherownright.org/spotlight/data/feature/api-access-and-data-sets)

**Full dataset**



* Full XML dataset can be created using OAI call
    *  [http://inherownright.org/oai?verb=ListRecords&metadataPrefix=oai_dc](http://inherownright.org/oai?verb=ListRecords&metadataPrefix=oai_dc) 
* Full tabular dataset can be created by using OAI call in OpenRefine
    * 
* Full dataset has been uploaded to [GitHub InHOR dataset repo](https://github.com/InHerOwnRight/InHOR-Dataset) as .xml and .csv files as of 03/23/2022–tabular version is very lightly cleaned in terms of streamlining column headers and slightly reordering columns, but otherwise unedited, and xml file is exactly what oai call returned. 

Dataset schema notes



* There are two fields for geographic information because of the different import processes for OAI and CSV. Records imported via OAI have a dc:coverage field, whereas records imported via CSV have a dcterms:spatial field (rendered "spacial" due to developer error).
* There are two fields for collection names because of the different import processes for OAI and CSV. Records imported via OAI have a dc:relation field, whereas records imported via csv have a dcterms:IsPartOf field.

**Derivative datasets**



* Correspondence dataset:
    * [In Her Own Right correspondence dataset 2021 - public version](https://docs.google.com/spreadsheets/d/1vFmIVZo97XFeD2ulgkRy3TwIJfXgTA27S1cILjq0npw/edit#gid=484301788)
* Martha Schofield correspondence subset
    * [Schofield correspondence dataset - public version](https://docs.google.com/spreadsheets/d/1tn1uauDJqsAO29DwQIWiU2Y1cyezB1Cu_7DPxp0PAXY/edit#gid=1902379567)
* Rosine dataset:
    * [https://github.com/swat-ds/datasets/tree/main/rosine](https://github.com/swat-ds/datasets/tree/main/rosine)


## Metadata schema

[Metadata guidelines - final version developed during final funding period](https://docs.google.com/document/d/1RLbwdUrgIH-3YeZwhCxYSC5c4ll8q6-0_N99VwgpjEU/edit)

Notes on parsing and record creation in the application



* How “contributing institution” works: code searches for the known repository names in the "rights" or "is part of" fields and parse the records based on the results. It is in either one or the other.
* Parsing: “ | “, “|”, and “;” are all interpreted by the system to indicate multiple entries in a field, and will make the entries appear as “entry1|entry2” 


## Dark Archive

In Her Own Right metadata and image files are preserved first with the originating institution. A portion of the metadata is also preserved in a dark archive at Lehigh University.


## Developer support 


#### Detailed Application Build Instructions



* See README on GitHub: [https://github.com/InHerOwnRight/InHerOwnRight-Application](https://github.com/InHerOwnRight/InHerOwnRight-Application) 


#### Application maintenance

Application maintenance will include software upgrades and security patches to Linux, Ruby, and Rails, as well as debugging and minor schema changes.


## Website/Spotlight

**Website search default sorting/weighting**

The search results are returned with the highest "relevancy" score first. This figure is calculated based on the number of times the search term appears in a document, how rare the term is across all documents and how many words total are in a document. We can apply "boosts" that override the relevancy score (ex: a while back we reduced the boost for the transcription field to prioritize hits outside of that field). More information here if you're interested: [http://www.solrtutorial.com/solr-search-relevancy.html](http://www.solrtutorial.com/solr-search-relevancy.html)

**Spotlight**



* General documentation
    * [https://github.com/projectblacklight/spotlight/wiki/Configuration-settings](https://github.com/projectblacklight/spotlight/wiki/Configuration-settings)
* Documentation for creating exhibits (with examples)
    * [https://exhibits.stanford.edu/exhibits-documentation](https://exhibits.stanford.edu/exhibits-documentation)
    * https://spotlight-stage.library.ucsb.edu/starlight/documentation/feature/spotlight-documentation

Tips and known issues:



* When you create an exhibit, you can change the title later, but whatever URL slug you choose is permanent


## Visualizations


### Subject Guide Visualization

[http://inherownright.org/visualization](http://inherownright.org/visualization)



* Location in codebase:

    [https://github.com/InHerOwnRight/repositories/tree/master/app/assets/javascripts/visualizations](https://github.com/NeomindLabs/pacscl-rails/tree/master/app/assets/javascripts/visualizations)



### Map Visualization

[http://inherownright.org/map](http://inherownright.org/map)



* Uses [Blacklight Maps](https://github.com/projectblacklight/blacklight-maps)


## 5-year Work Plan (2022-2027)



* PACSCL 2022 budget includes maintenance for the In Her Own Right system as presented to the PACSCL Sustainability working group.
    * Maintenance includes:
        1. System software upgrades
        2. Basic troubleshooting of current system status
        3. Content growth
            1. OAI harvests
            2. CSV ingests
            3. Troubleshooting new content
            4. Onboarding new contributors
* Administration
    * Tech Soup annual administrative fee for use of AWS credits (PACSCL manages)
    * Budget
        4. Neomind/vendor maintenance
        5. AWS costs
        6. Tech Soup fee
* Current project team will continue to promote content
* Current project team will meet quarterly to review
    * State of the system
    * User analytics
    * Promotional efforts
    * Future initiatives
* Expectations for adding content will be determined in first twelve months of post-production period.



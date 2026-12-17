.. _researchers_experiment_data:

Downloading data
==============================

What data can I access?
-----------------------------------

You can access:

- response data from responses for which you have confirmed consent in the Consent Manager

- account, demographic, and child data associated with those responses. (You will see these accounts under 'Manage Participants' as well; if some siblings but not others have participated in one of your studies and you have confirmed consent, you will only see the siblings who have participated.)

- video clips associated with those responses (consent videos plus any video collected during the session), unless the participant withdrew video during the exit survey.

.. admonition:: How does it work when participants withdraw video?
   
   If the participant selected the 'withdraw video' option in an exit-survey frame at the end of the study, all video except for the consent video is unavailable (and will be deleted from CHS servers as well in 7 days). You will still be able to see the consent video in the consent manager. The fact that video has been withdrawn is included in the response data.
   
   There is a potential rare edge case where you access video while the participant is still doing the study, and then they withdraw, so you should still verify that none of your participants have withdrawn video.

Viewing all study videos
----------------------------------------
To view all video responses to your study from sessions with confirmed consent, click 'View Responses' from the study detail page and then click 'Videos'. 
You can filter on video name.

.. TO DO: update this screenshot with one containing the Response Summary tab

.. image:: _static/img/attachments.png
    :alt: View all study videos

The format of the video names is `videoStream_{study_uuid}_{order-frame_name}_{response_uuid}_{timestamp}_{randomDigits}.mp4`

You can match up the videos with their corresponding sessions using the `response_uuid` segment, and determine which frame each came from using the `order-frame_name` segment (e.g., `0-video-consent` or `5-alternation-trial`). 

Videos can be downloaded individually here or from the 'Individual Responses' view.  You also have the option of bulk downloading all consent videos for your study, or bulk downloading all responses. The bulk download will take place asynchronously, so once the videos have been downloaded and put in a zip file, you will get an email telling you this is done.


What sorts of data (besides video) are collected during a study?
-----------------------------------------------------------------

A response record is created each time a participant
starts the study. It includes a timestamp, 
condition assignment, the sequence of frames the participant actually
saw, and frame-specific information for each frame. 

Each frame type may save different data, e.g. form responses or videos played; frames that record webcam video include the video filename(s). The data captured by a
particular frame are listed in the frame documentation under "Data collected."

Additionally, event data is captured for each frame
and included under an eventTimings key within the frame data JSON,
minimally including a timestamped event when the user proceeds to the
next frame. These events are listed under "Events" in the frame documentation.

Hashed and global IDs
------------------------

Overview
~~~~~~~~~

There are "global IDs" you can download for **account**, **child**, and **demographic snapshot** data. You only need them if you need to link participants across studies, either for longitudinal analysis or financial accounting. You may not publish them. Usually, you can just use the regular hashed ID fields which are six-character strings.

Why two different IDs?
~~~~~~~~~~~~~~~~~~~~~~~

CHS participants may take part in studies from a variety of labs. This means that if researchers directly use the unique database identifiers ("global IDs") for accounts, children, and demographic data snapshots, different labs will be using the same identifiers for the same children. That's important to allow collaboration in cases where you have IRB approval to combine data from different studies, but it also means that if you and another lab both published those global IDs, someone else could come along and link data from a participant who did both studies. Usually this would be ok, but in some cases information that wasn't sensitive on its own in either study could be combined to produce more sensitive or identifying information. So we provide "hashed IDs" which are study-specific and can be published.

What if we do need to link participants across studies and want to publish the data?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

There are two options: 

1) You can generate your own random unique IDs and replace the global IDs with those in your published data files. 

2) You can publish a table of mappings from the hashed ID in one study to the hashed ID in the other, e.g. a CSV file with Study_1_ID, Study_2_ID, etc. headers.

If you do this and come up with scripts that help with the workflow, please share them to help your fellow researchers! You can also file a Github feature request on the lookit-api repo; we will likely offer a convenient download for option 2 once there is demand.

What are the regular IDs?
~~~~~~~~~~~~~~~~~~~~~~~~~~

The regular hashed IDs are six-character strings (like `6RYE3U`) that uniquely identify an account, child, or demographic snapshot **within a particular study**. The same child will always have the same hashed ID within a particular CHS study, but that child would have a different hashed ID in a different study, even one you were running.

These hashed IDs are shown in the consent manager, individual responses, all responses, and email participant views, and may be called simply IDs.

Technical details: The hashed IDs are created by combining the global ID, your study UUID, and a random "salt" associated with your study, running that through a SHA256 hash algorithm, and converting the first 30 bits to a base-32 string representation. Based on `"birthday paradox" calculations <https://en.wikipedia.org/wiki/Birthday_attack>`_, we would expect about a 0.1% chance of collisions with 1500 records. A salt is used in addition to the study UUID because the study UUID is easily publicly accessible (e.g. in your study URL) to make it harder to use lookup tables. This procedure would make it quite hard to match IDs across studies. It is meant as a strong deterrent but, given the consequences and the existence of other unavoidable methods for linking responses across studies (e.g., looking at video), it is not a level of security that would be appropriate for, say, hashing passwords.

.. _Response download options:

Viewing all study responses
------------------------------
To view all of the responses to a study with confirmed consent, click 'View Responses' from the study detail page and then click 'All Responses.' You must have permission to view this study's responses, which means you must have a Study admin, researcher, or analysis role. (If you can view preview responses, you will be able to access this same page, but only preview data will be included.)

.. TO DO: update this screenshot with one containing the Response Summary tab and tallied response count

.. image:: _static/img/all_responses.png
    :alt: View all responses
    
Responses only show up in this view once you have confirmed that the participant provided informed consent to participate using the Consent Manager.

.. admonition:: Preview data is included in all responses!
   
   Previewing a study is designed to work *exactly* the same way as participating, including saving data that you can see with other responses. This is intended to support researchers in preparing data analysis workflows and ensuring that data are formatted as expected before starting data collection. But you'll need to either (a) filter out responses where is_preview is True, or (b) use the "Delete all preview data" button to remove preview responses prior to data download.

Choosing what participant information to include
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To limit the potential for accidental disclosure of identifying information about your participants, it is best to limit what you even download to what you actually need. The checkboxes at the top allow you to decide what potentially-identifying information to include in the response data files. This also aids in developing a straightforward workflow for publishing your raw data, since you will need to avoid publishing names, birthdates (or information that can be used to calculate a birthdate), and global IDs.

.. TO DO: update this screenshot with one containing the Response Summary tab and tallied response count

.. image:: _static/img/all_responses_options.png
    :alt: Download options for all response data

.. admonition:: What can and can't I publish?

    The main items you need to avoid publishing are global IDs, birthdates, names, and demographic survey responses if they can be linked to video also published. For convenience, we note specific fields that must be redacted for publication in the CSV data dictionaries. However, if any of this is unfamiliar, please review the CHS `Terms and Conditions <https://childrenhelpingscience.com/termsofuse>`_!

On the left are options for downloading information about the age of the participant. You can choose to download actual birthdates, exact ages in days, and/or a rounded age. The rounded age is rounded to the nearest 10 days for children under 365 days and to the nearest 30 days after that. 

On the right are options for other participant data to download - name, gender, etc. Again, it's best to only download what you actually need! You can also choose to download a separate child data file so that your response data has only the child ID in it.

The response overview data dictionary has detailed explanations of each of these optional fields.

Data download formats
~~~~~~~~~~~~~~~~~~~~~~~~~~

There are several formats available to download your data:

The raw data is available in **JSON** format; this is a structured, human-readable text format where you will be able to see how data is nested (e.g., a form response within a form within a frame). However, it may require more processing to use in your data analysis workflow (for instance to load it into R). 

For convenience, several options are provided for downloading data in CSV (comma separated value) format. CSV data can be easily examined in your spreadsheet editor of choice (like Excel) and loaded into programs like R for analysis.

The **response overview** file provides high-level information about each response and the participating child, with one row per response (a "wide" format). Not everything is included here, because there can be a lot of data per response (e.g., events collected each time the participant clicks something). You can download a data dictionary along with the response overview; this file provides information about how to interpret each column of the data file. When you publish your data, it is always a good idea to include a data dictionary, so this gives you a head start!

The **response frame data** file(s) provide all the data that was collected throughout the session. This is provided as a ZIP archive with one file per response. This data is in a "long" format, where there are few columns and each row represents a single piece of information. So each response will be associated with many rows. You can download a data dictionary for the frame data, too! Because the exact types of data collected will vary across studies based on what frames you use, what questions are in your forms, and so on, you will need to fill in some of the data dictionary to explain what the various fields mean. Some of the data dictionary is filled out for you, and there are placeholders for the study-specific explanations you'll need to add.

The **child data** files provide information about each child associated with at least one study response. There is one row per child, and all of the data from that child's sign-up is available: birthdate, gender, gestational age at birth, languages, conditions, etc. A data dictionary is available. This file is the only one not affected by the selections you make about which potentially-identifying information to include: it will always have names, birthdates, etc. The idea is that if you need that information, you can keep it separate from the response data which you might share more broadly.

Frame IDs
~~~~~~~~~~~~~~

Each frame in a response is identified by an ID, which you will see in both the video filenames and the data downloads. This is generally based on what you called the frame in your protocol's "sequence." When the study starts, your protocol is parsed to create an ordered list of frames, for instance expanding out any groups and randomizers. The frame IDs you will see in the data (response__sequence.0, response__sequence.1, etc. in the response overview CSV; "sequence" in the JSON; ``frame_id`` in the frame data CSV) start with the index of the frame, starting from 0. For instance, if you started off with frames 

.. code::

    video-config
    video-consent
    test-trial
    exit-survey
    
then you would see frame IDs

.. code::

    0-video-config
    1-video-consent
    2-test-trial
    3-exit-survey
    
These numbers are preserved if someone skips around in the study (due to e.g. selectNextFrame sending to a different frame than the next one, or skipping to the exit survey). E.g. if the participant skipped to the exit survey right after consent, you might see a sequence

.. code::

    0-video-config
    1-video-consent
    3-exit-survey
    
If the participant repeats a frame (e.g. by navigating using a "previous" button, selectNextFrame sending them back, or repeating a frame after pausing) then the sequence will show the actual order they saw frames in, with ``-repeat-N`` added after repeated frames as needed. For example, if the participant paused the test trial twice and started from the beginning each time, you would see:

.. code::

    0-video-config
    1-video-consent
    2-test-trial
    2-test-trial-repeat-1
    2-test-trial-repeat-2
    3-exit-survey


.. _individual_responses:

Viewing individual study responses
-----------------------------------

To inspect single responses to your study, navigate to your study and click 'View Responses,' then click the 'Individual Responses' tab. You must have permission to view this study's responses, which means you must have a Study admin, researcher, or analysis role. (If you can view preview responses, you will be able to access this same page, but only preview data will be included.)

Responses only show up in this view once you have confirmed that the participant provided informed consent to participate using the Consent Manager. Both preview and real responses will show up here (depending on your permissions), but preview responses are marked with a "P". Each non-preview response will also show a green checkmark (tallied) or red X (untallied) in the same left-hand column (see :ref:`Tallied and untallied responses <tallied_response_status>`).

At the top left of the page, you will see information about the number of responses that are available (approved consent), with rejected consent, and that are pending consent judgement. There is also a link to the :ref:`Consent Manager page <coding-consent>` for your study. For external studies, you will only see the number of responses available. For all studies, this box also shows how many of these responses are tallied, with a link to the :ref:`Response Count Summary <response_count_summary>`.

.. image:: _static/img/view_individual_responses_1.png
    :alt: View individual responses (top of page).

The table contains information about all responses to your study. The box at the top-right of the page lets you know which response is currently selected. This box shows you any feedback left by the parent during the exit frame (internal studies only). It also contains a link to easily send the family a message about this response (opens the :ref:`Contact Participants page <contacting_participants>` in a new browser tab).

.. image:: _static/img/view_individual_responses_2.png
    :alt: View individual responses table.

.. _box_above_ind_resp_table:

When you click on a response row in the table, details about that response are updated in the box above the table as well as in the "Response details" box at the bottom-right of the page. The bottom-left the page shows information about the response's tally status, and contains options for downloading video and data from this particular response, and for viewing/creating feedback for the family (see section :ref:`"Leaving feedback" <leaving_feedback>`).

.. TO DO: update this screenshot with one that (1) has the tallied status box and (2) has video files (from staging/production)

.. image:: _static/img/view_individual_responses_3.png
    :alt: View individual responses table.

Any videos linked to this response will be shown in the "Download videos" box.

The "Download response" box allows you to download the data from that particular response in one of several formats:

- **JSON**: JavaScript Object Notation, a structured text format.
- **CSV summary**: a "wide format" overview with basic information about the participant and response, such as condition assignment.
- **CSV frame data**: a "long format" detailed list of data collected in each frame during this response, complementary to the CSV summary.

.. _using_the_ind_responses_table:

Using the Individual Responses table
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The table contains the following information about each response:

- **Tallied/preview status**: (First column, no heading). "P" for preview responses. All other responses show either a green checkmark (tallied) or red X (untallied). See :ref:`Tallied and untallied responses <tallied_response_status>`.
- **Tally Settlement**: (Second column, no heading). An open lock icon and the number of days left to change the response's tallied status, or a closed lock icon if it can no longer be changed. This column will appear starting on January 1, 2027. See :ref:`The 2-week window for changing tallied status <tally_settlement>`.
- **Child ID**: Child's hashed (study-specific) ID and first name.
- **Response ID**
- **Date**: The date/time when the response was first created, in Coordinated Universal Time (UTC).
- **Time Elapsed**: Time passed since the response was first created.
- **Exit Frame Status**: (Internal studies only). Whether or not the participant completed the exit frame during this session. Possible values are "Complete" and "Incomplete".
- **Payment Status**: Optional, researcher-editable field for tracking the payment status for each session. The possible values are (blank), "Needs review", "To pay", "Do not pay", and "Paid".
- **Session Status**: Optional, researcher-editable field for tracking the session status. The possible values are (blank), "To schedule", "Scheduled", "Session attended", "Session complete", "Follow up", "Communication complete", "Withdrawn or closed".
- **Star**: Optional, researcher-editable field for flagging responses. The stars toggle between an "on" (yellow) and "off" (gray) state.

**Researcher-editable fields**

The last three columns in the list above ("Payment Status", "Session Status", "Star") are researcher-editable and completely optional. These columns are meant to help researchers manage the various states of their responses throughout data collection. You can filter/sort/search the table for these values, and they will appear in the response data downloads. These column values do not have any effect on other parts of the platform (e.g. what the participant sees about their response, whether the child is :ref:`counted as "having participated"<what-counts-as-participated>` in your study). Feel free to use these columns however makes sense for your study and work flow, or just ignore them!

**Search, filter, and sort**

The "Search" bar at the top-right of the table will search *all* of the text values in the table, including dates/times and drop-down values, and display any rows that contain a match. The search is case-insensitive and will match partial strings. For example, searching for "john" will match "John", "john", "Johnson", etc.

You may want to narrow down your search to a specific column. For most columns, you can filter the responses for specific values using the input boxes at the bottom of the column. For "Child ID", "Response ID", and "Time Elapsed", you can start typing and the responses will be filtered based on any partial matches. For "Date", you can click on the empty box to bring up the built-in date range options, or enter a custom date range (select the "None" option to remove the filter). For the tallied/preview status, "Tally Settlement", "Exit Frame Status", "Payment Status", "Session Status", and "Star" columns, you can filter using the drop-down options (select the first empty option in the drop-down to remove the filter).

You can combine multiple search/filters, and they will continue to be applied until you delete or un-select them. The text below the table that tells you your total number of responses will also remind you whenever you are searching/filtering your responses.

.. TO DO: update this screenshot with one containing all table columns and filters

.. image:: _static/img/individual_responses_table_filtered.png
    :alt: Text beneath the individual responses table that says "Showing 1 to 8 of 8 entries (filtered from 40 total entries)."

Similarly, the :ref:`box above the table <box_above_ind_resp_table>` will remind you which response is currently selected. This is useful since the selected response might not be visible if you have searched/filtered the responses.

You can also sort the table according to the tallied/preview status and Star column values to get e.g. all of the starred or preview responses at the top of the table. Sorting by the "Tally Settlement" column puts the responses that will settle soonest at the top of the table.

.. TO DO: update this screenshot with one that shows tally settlement column and sorting on tally settlement

.. image:: _static/img/individual_responses_table_sorted.png
    :alt: Individual responses table sorting on the preview and star columns.

Click on the column header to sort the table by that column. Clicking once will sort in ascending order, clicking again will sort in descending order, and clicking a third time will un-sort. The column that is currently sorted will have a small arrow next to the column name.

.. _leaving_feedback:

Leaving feedback
~~~~~~~~~~~~~~~~~~~~

On the "Individual Responses" page, you can leave feedback to participants. A lot of the motivation and reward families get from participating in research in person is the social interaction and knowledge that a real human appreciates their time and thinks their kid is super interesting. Feedback is essentially meant to approximate that from an online lab! Typically you might include a quick thanks-again, confirmation that everything worked ok (e.g., everything worked great, we can clearly see him looking right and left), some friendly personalized comment about the child/parent, and a response to any questions parents left in the exit survey. Families can see their feedback by going to Studies -> Past studies, but it is not emailed to them, so don't use this for anything where you really need to reach them (e.g., this is not a good way to send a gift card code!). 

.. _tallied_response_status:

Tallied and untallied responses
-----------------------------------

Every non-preview response to your study is either **tallied** or **untallied**. A tallied response is one that counts as a "real" session on CHS. For example, a family who clicks into your study and then immediately leaves usually should not be tallied. This applies to all studies, whether or not you have set a :ref:`response limit <response_limit>`.

The tallied status of your responses is used to:

- **Determine which responses use points** from your lab's point bank, starting with responses created on January 1, 2027. Each tallied response uses 1 or 2 points (see :ref:`Pricing <pricing>` for details). Untallied responses do not use any points.
- **Track progress toward your study's response limit**, if you have set one. When the number of tallied responses reaches the :ref:`response limit <response_limit>`, your study will be paused automatically.

CHS sets the tallied status of each response automatically, based on the information that we have about it (see :ref:`Which responses are tallied? <tallied_criteria>`). You can change the tallied status of any individual response. For responses created on or after **January 1, 2027**, you will have **2 weeks** after the response was created to make any changes. After that, the tallied status is **settled** and can no longer be changed (see :ref:`The 2-week window for changing tallied status <tally_settlement>`).

.. important::

    Starting on January 1, 2027, make sure to check the tallied status of your responses regularly during data collection (for instance, once a week), so that you can make any changes before the responses settle.

.. _tallied_criteria:

Which responses are tallied?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A response is automatically tallied if:

.. rst-class:: tallied-criteria-list

- It is not a preview
- The child is eligible

Responses to external studies are automatically tallied based only on the criteria above. For internal studies (Lookit and jsPsych), a response must also meet these criteria in order to be tallied automatically:

.. rst-class:: tallied-criteria-list

- It is complete
- It contains a consent frame
- Its most recent consent ruling is accepted or pending (not rejected)

These automatic criteria will not always get it right, so you may need to change the tallied status of some responses. In general, a response **should be tallied** if:

- The correct child participated
- The child was eligible for the study
- The family participated in good faith (i.e. they are not a confirmed spam or fraudulent participant)

This is true even if you are not able to use the response in your analysis, for instance because the child was fussy or there were technical problems.

Here are some common reasons for changing a response's tallied status:

- **Internal studies**: The family left during the final trial, so the response was not marked "complete" and was automatically untallied. If you will compensate the family and/or include this session in your sample, you can change the response to **tallied**.
- **External, asynchronous studies**: The family did not complete your study. You can change the response to **untallied** (see :ref:`Tallied status for external studies <tallied_external>`).
- **External, synchronous studies**: The family did not schedule a session. You can change the response to **untallied** (see :ref:`Tallied status for external studies <tallied_external>`).
- **All studies**: The participant is a confirmed spam or fraudulent participant (see :ref:`Spam prevention <spam_prevention>`). You can change the response to **untallied**.

.. _changing_tallied_status:

Viewing and changing tallied status
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

On the :ref:`Individual Responses <individual_responses>` page, a green checkmark or red X appears in the same table column as the preview indicator, showing whether each (non-preview) response is **tallied** or **untallied**.

.. image:: _static/img/individual_responses_tallied_icons.png
    :alt: Individual responses table showing green checkmark (tallied) and red X (untallied) icons alongside the preview indicator.

When you select a response row, a **"Tallied response status"** box appears beneath the table. Clicking on the tallied/untallied icon will cause the page to scroll down to this box. This box shows:

- Whether the response meets each individual criterion for being tallied (see :ref:`Which responses are tallied? <tallied_criteria>`).
- Whether a researcher has manually overridden the automatically-determined tallied/untallied status for this response.
- Whether or not the tally status of the response can still be changed.

.. image:: _static/img/tallied_not_settled.png
    :alt: Tallied response status box beneath the Individual Responses table, showing criteria breakdown, override status, and whether the tally status can still be changed.

Preview responses are never tallied, and their tallied status can't be changed.

.. image:: _static/img/preview_not_tallied.png
    :alt: Tallied response status box for a preview response, with a message that preview responses aren't tallied.

To change the tallied/untallied status for the selected response, click the **"Change tallied status of this response"** button in this box. You will see a pop-up box asking you to confirm the change. The pop-up contents will vary depending on whether the study is internal or external, and whether you are changing to tallied or untallied.

.. image:: _static/img/individual_responses_change_to_untallied.png
    :alt: Notifications for tally status change.

After you click Update to save the change, a small notification at the bottom of the page will confirm the update, and both the icon in the response row and the tallied/untallied counts above the table will update to reflect the new status. If your study has a response limit, and the change causes the study to reach its response limit (triggering an automatic pause) or causes the count to drop back below the limit, you will also see a notification about this.

.. image:: _static/img/individual_responses_tally_change_confirmation.png
    :alt: Notifications for tally status change.

You can change the tallied status of a response any number of times until it settles.

.. _response_count_summary:

Response Count Summary
~~~~~~~~~~~~~~~~~~~~~~~~

To see the total number of tallied and untallied responses for your study, click 'View Responses' on your study page and then click the 'Response Count Summary' tab. Preview responses are not included in these totals. For internal studies, the numbers in parentheses show how many of the responses are still waiting for a consent ruling. This page also lists the criteria that are used to tally responses automatically for your study type.

.. SCREENSHOT TODO: Response Count Summary page, ideally for an internal study that has some
   responses with pending consent.
    .. image:: _static/img/response_count_summary.png
    :alt: Response Count Summary page showing the total number of tallied and untallied responses for a study.

.. _tally_settlement:

The 2-week window for changing tallied status
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For responses created on or after **January 1, 2027**, you can change the tallied status for **14 days (2 weeks)** after the response was created. Once this window has closed, the response's tallied status is **settled** overnight. The first responses will settle on January 15, 2027. A settled response:

- Keeps the tallied/untallied status that it had when it settled, whether that status was set automatically or by a researcher.
- Can no longer have its tallied status changed by researchers.
- Will not change its tallied status for any other reason. For instance, if you make a consent ruling for a response after it has settled, the consent ruling will be saved, but it will not change the response's tallied status.

A response's settled status is final, and it determines whether that response uses points from your lab's point bank. The 2-week window gives you time to review your responses and correct their tallied status, while making sure that the number of points that your lab has used doesn't keep changing long after the sessions took place.

**Responses created before January 1, 2027**

These responses never settle, so you can change their tallied status at any time. Their tallied status does not affect your lab's fees or points. It only affects the progress toward your study's :ref:`response limit <response_limit>`, if you have set one.

**Tally Settlement column**

Starting on January 1, 2027, the :ref:`Individual Responses table <using_the_ind_responses_table>` will have a **Tally Settlement** column, which shows how much time is left to change the tallied status of each response. This is the second column in the table, and it does not have a heading.

- If the response has **not settled yet**, you will see an open lock icon and the number of days left until it settles. If the response will settle tonight, you will see "<1 day". When there are fewer than 3 days left, this text is highlighted in bold amber, so that you can easily find the responses that need your attention soon.
- If the response **has settled**, you will see a closed lock icon.
- If there is **no time limit**, you will see a dash. This applies to responses created before January 1, 2027, which never settle, and preview responses, which are never tallied.

Hover your mouse over this column to see the date when a response is expected to settle. You can sort the table by this column to bring the responses that will settle soonest to the top of the table, and filter the table using the "Settled" / "Not settled" drop-down options at the bottom of the column.

For internal studies, if you have any tallied responses that are still awaiting consent review, you will also see a blue info box at the top of the page. This box tells you how many of these responses there are and when the first of them will settle (see :ref:`Responses with pending consent <tally_settlement_pending_consent>`).

.. image:: _static/img/individual_responses.png
    :alt: Individual Responses page with an info box about a tallied response that is awaiting consent review, and the table showing the Tally Settlement column, with some responses settled and others showing the number of days left until they settle.

When you select a settled response, the "Tallied response status" box beneath the table will show a message that the tallied status of this response has settled and can no longer be changed, instead of the "Change tallied status of this response" button.

.. image:: _static/img/tallied_settled.png
    :alt: Tallied response status box for a settled response, with a message that the tallied status can no longer be changed.

.. _tally_settlement_pending_consent:

**Responses with pending consent (internal studies)**

For internal studies, responses only appear in the Individual Responses table once you have accepted their consent in the :ref:`Consent Manager <coding-consent>`. However, responses that are still waiting for a consent ruling are counted as tallied (as long as they meet the other criteria), and if a response's consent is still pending when it settles, **it will settle as tallied**. This means that it's important to review consent for all responses within 2 weeks, so that any responses with rejected consent are untallied before they settle.

If your study has any unsettled responses that are counted as tallied and are still waiting for a consent ruling, you will see a message at the top of the Individual Responses page, telling you how many of these responses there are and when the first of them will settle. This message turns yellow when there are fewer than 3 days left before the first of these responses settles. Click the "Review consent" link in this message to go to the Consent Manager.

The number of responses with pending consent is also shown at the top left of the Individual Responses page. Click the "See consent manager" button to review them. The Consent Manager shows you how your ruling will affect each response's tallied status (see :ref:`Consent rulings and tallied status <consent_tallied_status>`).

.. _tallied_external:

Tallied status for external studies
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For external studies, CHS creates a new response every time a family clicks the "Participate now" or "Schedule a time to participate" button for your study. CHS doesn't know what happens after the family leaves the CHS website, so all of these responses are tallied automatically (as long as the child is eligible). This means that **you will need to compare the responses on CHS with the records from your own study or scheduling platform**, and change any responses that did not result in a session to **untallied**.

To make this easier, CHS adds the child's hashed ID and the response ID to your study URL when the family clicks the button (see :ref:`Study URL <study-url>`). If you capture these values on your study or scheduling platform, you can match each record on your platform with the corresponding CHS response. If you don't capture these values, you may be able to match your records with CHS responses based on the response dates/times instead (keep in mind that the "Date" column on CHS is shown in UTC).

**Asynchronous (unmoderated) studies**

If the family did not complete your study, you can change the response to **untallied**.

**Synchronous (scheduled) studies**

For scheduled studies, CHS creates a response when the family clicks the "Schedule a time to participate" button, whether or not they actually book an appointment. You should check which of these responses resulted in a scheduled session, and change the response to **untallied** if the family did not schedule a session. For instance, the family may have looked at your scheduling page and decided not to book a session, or they may have clicked the button more than once and only booked a single session.

Because responses :ref:`settle 2 weeks after they are created <tally_settlement>`, you will often need to set the tallied status of a response *before* the scheduled session takes place. That's OK! For scheduled studies, the tallied status should reflect whether CHS successfully matched a participant with your study (i.e. the family scheduled a session), not what happened during the session itself. So a response that resulted in a scheduled session should stay tallied, even if the session doesn't go as planned (e.g. the child was fussy, there were technical problems, or you can't use the data in your analysis).

The exceptions are:

- **No-shows**: The family did not attend their scheduled session (and did not reschedule).
- **Spam or fraudulent participants**: You have confirmed that the participant is not genuine (see :ref:`Spam prevention <spam_prevention>`).

If you find out about a no-show or spam participant before the response settles, you can change it to **untallied** yourself. If the response has already settled, please contact us (see :ref:`Problems or concerns about tallied status <tallied_problems>`).

.. tip::

    You can use the optional :ref:`Session Status column <using_the_ind_responses_table>` to keep track of which responses resulted in a scheduled session. For example, you could mark each response as "Scheduled" once you have matched it with an appointment in your scheduling platform, and then filter the table to find responses with a blank Session Status that still need to be checked. Remember that the Session Status column is just for your own records: it does not change the tallied status of the response.

.. SCREENSHOT TODO: Individual Responses table for an external, synchronous study, showing a
   mix of tallied/untallied responses, and the Session Status column being used to track which responses resulted in a scheduled session.
    .. image:: _static/img/individual_responses_external_sync_tallied.png
    :alt: Individual responses table for a scheduled external study, showing tallied and untallied responses alongside the Session Status column.

.. _tallied_problems:

Problems or concerns about tallied status
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If a tallied status update fails, try refreshing the page to make sure that the data on the page is up-to-date, and then try making the change again.

If you think that a response has settled with the wrong tallied status, please contact staff in the #tech-support channel on Slack or email support@childrenhelpingscience.com. For instance, this might happen if:

- A family did not attend a scheduled session that took place more than 2 weeks after they clicked the "Schedule a time to participate" button.
- You confirmed that a participant was a spam or fraudulent participant after their response had already settled.
- A response settled before you were able to make a consent ruling.

Please include your study name, the response ID(s), and a brief explanation of why the tallied status should be changed. CHS staff will review your request.

You are also welcome to contact us on Slack or by email if you have any other questions or concerns about tallied status, points, or the 2-week window for changing tallied status.

Structure of JSON response data
-----------------------------------

The data saved when a subject participates in a study varies based on how that experiment is defined. Let’s start by looking at an example of the data you can download about a single response. (The ``eventTimings`` objects have been shortened to show just a single event.)

.. code:: json

    {
        "response": {
            "id": 1190,
            "uuid": "d96b3ba5-6806-4c09-86e2-77456163eb5a",
            "date_created": "2023-11-16 23:48:40.427194+00:00",
            "completed": true,
            "withdrawn": false,
            "eligibility": [
                "Ineligible_CriteriaExpression",
                "Ineligible_Participation"
            ],
            "parent_feedback": null,
            "birthdate_difference": 731,
            "video_privacy": "private",
            "databrary": "no",
            "is_preview": false,
            "sequence": [
                "0-video-config",
                "1-video-consent",
                "2-instructions",
                "3-mood-survey",
                "4-pref-phys-videos",
                "5-exit-survey"
            ],
            "conditions": {
                "4-pref-phys-videos": {
                    "showStay": 18,
                    "startType": 21
                }
            }
        },
        "consent": {
            "ruling": "accepted",
            "arbiter": "Becky  Gilbert",
            "time": "2023-11-16 23:51",
            "comment": null
        },
        "study": {
            "uuid": "0f620873-2847-4eeb-9854-df7898934c17"
        },
        "participant": {
                "global_id": "",
                "hashed_id": "6RYEUF",
                "nickname": ""
        },
        "child": {
            "global_id": "",
            "hashed_id": "ccNdL6",
            "name": "",
            "birthday": "",
            "age_in_days": "",
            "age_rounded": "960",
            "gender": "f",
            "language_list": "en egy",
            "condition_list": "autism_spectrum_disorder multiple_birth",
            "age_at_birth": "40 or more weeks",
            "additional_information": ""
        },
        "exp_data": {
            "3-mood-survey": {
                "active": "4",
                "rested": "1",
                "healthy": "2",
                "eventTimings": [
                    {
                        "eventType": "exp-mood-questionnaire:nextFrame",
                        "timestamp": "2018-07-06T23:56:06.459Z"
                    }
                ]
            },
            "0-video-config": {
                "eventTimings": [
                    {
                        "eventType": "exp-video-config:recorderReady",
                        "timestamp": "2018-07-06T23:54:59.548Z",
                        "streamTime": null
                    }
                ]
            },
            "2-instructions": {
                "eventTimings": [
                    {
                        "eventType": "exp-physics-intro:nextFrame",
                        "timestamp": "2018-07-06T23:55:53.530Z"
                    }
                ]
            },
            "1-video-consent": {
                "videoId": "videoStream_0f620873-2847-4eeb-9854-df7898934c17_1-video-consent_d96b3ba5-6806-4c09-86e2-77456163eb5a_1530921346557_292",
                "videoList": [
                    "videoStream_0f620873-2847-4eeb-9854-df7898934c17_1-video-consent_d96b3ba5-6806-4c09-86e2-77456163eb5a_1530921346557_292"
                ],
                "eventTimings": [
                    {
                        "eventType": "exp-video-consent:recorderReady",
                        "timestamp": "2018-07-06T23:55:46.558Z",
                        "streamTime": 0
                    }
                ]
            },
            "5-exit-survey": {
                "feedback": "",
                "birthDate": "2018-07-03T04:00:00.000Z",
                "useOfMedia": "private",
                "withdrawal": false,
                "eventTimings": [
                    {
                        "eventType": "exp-exit-survey:nextFrame",
                        "timestamp": "2018-07-06T23:57:02.201Z"
                    }
                ],
                "databraryShare": "no"
            },
            "4-pref-phys-videos": {
                "videoId": "videoStream_0f620873-2847-4eeb-9854-df7898934c17_4-pref-phys-videos_d96b3ba5-6806-4c09-86e2-77456163eb5a_1530921371545_923",
                "videoList": [
                    "videoStream_0f620873-2847-4eeb-9854-df7898934c17_4-pref-phys-videos_d96b3ba5-6806-4c09-86e2-77456163eb5a_1530921371545_923"
                ],
                "videosShown": [
                    "https://s3.amazonaws.com/lookitcontents/exp-physics-final/stimuli/stay/webm/sbs_stay_near_mostly-on_book_c2_green_NN.webm",
                    "https://s3.amazonaws.com/lookitcontents/exp-physics-final/stimuli/stay/webm/sbs_stay_mostly-on_near_book_c2_green_NN.webm"
                ],
                "eventTimings": [
                    {
                        "eventType": "exp-video-physics:recorderReady",
                        "timestamp": "2018-07-06T23:56:11.549Z",
                        "streamTime": 0
                    }
                ]
            }
        }
    }

There are six top-level keys in this data: ``response``, ``consent``, ``study``, ``participant``, ``child``, and ``exp_data``. 

The ``study``, ``participant``, and ``child`` information should be fairly self-explanatory: which study does this response pertain to, which family account created the response, and which child was participating. (The child key ``age_at_birth`` refers to gestational age in weeks at birth.) You can find more detail about all of these fields by looking at the CSV data dictionaries available under All Responses; they are "flattened" for the CSV so that the "global_id" field under "child" becomes "child_global_id", for instance.

The ``response`` data contains information concerning this particular session: when it happened, what condition the child was assigned to, the parents' responses from the exit survey, whether the session was completed, etc. The response properties are described below:

-  **id**: short unique ID for the response
-  **uuid**: long unique ID for the response (should be used as primary identifier)
-  **date_created**: timestamp for when the response was created (i.e. when the session began)
-  **completed**: A ``true``/ ``false`` flag indicating whether or not the participant submitted the last frame of the study. Note that this may not line up with your notion of whether the participant completed the study, in two ways: first, ``completed`` will be ``true`` even if the participant leaves early, as long as they submit the exit survey which they skip to when pressing F1. Second, ``completed`` will be ``false`` if they don’t submit that exit survey, even if they completed all of the important experimental parts of the study.
-  **withdrawn**: A ``true``/ ``false`` flag indicating whether or not the participant withdrew permission for viewing/use of study video (beyond consent video). If ``true``, the video repsonses will not be available and must not be used.
-  **eligibility**: List of eligibility codes, separated by spaces. Can be either ``Eligible`` or one or more of: ``Ineligible_TooYoung``/ ``Ineligible_TooOld``, ``Ineligible_CriteriaExpression``, ``Ineligible_Participation``. These eligibility categories are meant to help researchers determine whether the child was eligible for the study *at the time that they started the study session*. If this list contains one or more of the 'Ineligible' categories, then the family would've seen some red eligibility warning text on the page when they began the study session.
-  **parent_feedback**: Freeform parent feedback entered into the exit survey, if any. This field may incidentally contain identifying or sensitive information depending on what parents say, so it should be scrubbed or omitted from published data.
-  **birthdate_difference**: Difference in days between birthdate entered in exit survey, if any, and birthdate of registered child participating. Positive values mean that the birthdate from the exit survey is LATER. Blank if no birthdate available from the exit survey.
-  **video_privacy**: Privacy level for videos selected during the exit survey, if the parent completed the exit survey. Possible levels are ``private`` (only people listed on your IRB protocol can view), ``scientific`` (can share for scientific/educational purposes), and ``public`` (can also share for publicity). In no cases may videos be shared for commercial purposes. If this is missing (e.g., family stopped just after the consent form and did not complete the exit survey), you must treat the video as ``private``.
-  **databrary**: Whether the parent agreed to share video data on Databrary - ``yes`` or ``no``. If missing, you must treat the video as if ``no`` were selected. If ``yes``, the video privacy selections also apply to authorized Databrary users.
-  **is_preview**: A ``true``/ ``false`` flag indicating whether or not this response was generated by a researcher previewing the experiment. Preview data should not be used in any actual analyses.
-  **sequence**: A list containing the sequence of **frames** the subject actually saw (after running randomization, etc.). If the participant ended the study early, then this list will not contain all the frames in the study. The frame names follow the pattern ``<order>-<frame.id>``, where ``<order>`` is the order in the overall sequence where this **frame** appeared, and ``<frame.id>`` is the identifier of the frame as defined in the ‘frames’ property of the experiment structure.
-  **conditions**: An object containing information about conditions to which the subject was assigned in any frames that do randomization (choice frames). Keys are in the format ``<order>-<frame.id>`` corresponds with the ``<order>`` from the ‘sequence’ of the *original* experiment structure, and the ``<frame.id>`` again corresponds with the identifier of the frame as defined in the ‘frames’ property of the experiment structure. Data will be stored in conditions for the *first* frame created by a randomizer (top-level only for now, i.e. not from nested randomizers). Values are objects containing mappings from condition names to their values for this session. The data stored by a particular randomizer can be found under ``data collected`` in the :ref:`Lookit experiment runner docs <elf:randomization>`


The ``consent`` key contains information about the consent ruling for this study session:

-  **ruling**: Most recent consent video ruling: one of ``accepted`` (consent has been reviewed and judged to indidate informed consent), ``rejected`` (consent has been reviewed and judged not to indicate informed consent -- e.g., video missing or parent did not read statement), or ``pending`` (no current judgement, e.g. has not been reviewed yet or waiting on parent email response')
-  **arbiter**: Name associated with researcher account that made the most recent consent ruling
-  **time**: Timestamp of most recent consent ruling, format e.g. 2019-12-09 20:40
-  **comment**: Comment associated with most recent consent ruling (may be used to track e.g. any cases where consent was confirmed by email)


The ``exp_data`` is a JSON object containing the data collected by each **frame** in the study. More on this below...

   
.. _Interpreting session data:

Interpreting ``exp_data``
-----------------------------------

Here’s an example of data collected during a session (note: not all
fields are shown):

.. code:: json

   {
       "sequence": [
           "0-intro-video",
           "1-survey",
           "2-exit-survey"
       ],
       "conditions": {
           "1-survey": {
               "parameterSet": {
                   "QUESTION1": "What is your favorite color?",
                   "QUESTION2": "What is your favorite number?"
               },
               "conditionNum": 0
           }
       },
       "exp_data": {
           "0-intro-video": {
               "eventTimings": [{
                   "eventType": "nextFrame",
                   "timestamp": "2016-03-23T16:28:20.753Z"
               }]
           },
           "1-survey": {
               "formData": {
                   "name": "Sam",
                   "favPie": "pecan"
               },
               "eventTimings": [{
                   "eventType": "nextFrame",
                   "timestamp": "2016-03-23T16:28:26.925Z"
               }]
           },
           "2-exit-survey": {
               "formData": {
                   "thoughts": "Great!",
                   "wouldParticipateAgain": "Yes"
               },
               "eventTimings": [{
                   "eventType": "nextFrame",
                   "timestamp": "2016-03-23T16:28:32.339Z"
               }]
           }
       }
   }

``exp_data`` is an object with three keys that correspond with the frame
names from ‘sequence’. Each of the associated values has an
``eventTimings`` property. This is a place to collect user-interaction
events during an experiment, and by default contains the ‘nextFrame’
event which records when the user progressed to the next **frame** in
the ‘sequence’. You can see which events a particular frame records by
looking at the "Events" section in its :ref:`frame documentation <elf:index>`.
Events recorded by a frame that does video recording will include
additional information, for instance to indicate when relative to the
video stream this event happened.

The other properties besides ‘eventTimings’ are dependent on the
**frame** type. You can see which other properties a particular frame
type records by looking at the "Data collected" section of its documentation.

Viewing demographics of study participants
-------------------------------------------
To view the demographics of participants that have responded to your study and have confirmed consent, click 'View Responses' from the study detail page and then click 'Demographic Snapshots.' You must have permission to view this study's responses, which means you must have a Study admin, researcher, or analysis role. (If you can view preview responses, you will be able to access this same page, but only preview data will be included.)

This list of demographic snapshots is generated by looping through all the responses to your study, and displaying the demographics of the associated participant.  If a participant has responded multiple times, the demographics will appear multiple times.  Demographic data is versioned, so the demographics associated with each
response will be the demographics that were current at the time the participant responded to the study.  

Similar to the "All responses" download options, you can choose whether to include participant global IDs in the data download. If you don't need them, we recommend omitting them to avoid potential for accidental disclosure.

You can download the demographics in JSON or CSV format. A CSV data dictionary is available for interpretation of the headers in the CSV file.

.. image:: _static/img/demographics.png
    :alt: View all study demographics
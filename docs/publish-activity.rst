######################
Publishing an activity
######################

Activities can be published from the listing page, or from an individual activity's detail page. 

*Publishing multiple activities from the activity listing page:*

.. figure:: images/publish-activity-list.png
    :width: 100 %
    :align: center
    :alt: Publishing multiple activities from the activity list.

*Publishing a single activity from the activity detail page:*

.. figure:: images/publish-activity-detail.png
    :width: 100 %
    :align: center
    :alt: Publishing a single activity from the activity detail page.

If the activity has been edited since it was first published, you will see the option to 'Republish'. Republishing is necessary to update your public data.

Publishing workflow
-------------------

**Checking core elements**

After clicking to publish an activity, IATI Publisher will check first for 'core element' completeness. It is recommended that you populate core elements based on IATI Standard rules and most donor governments’ publishing requirements. 

Core elements are labelled with yellow rings in the IATI Publisher interface:

.. figure:: images/publish-core.png
    :width: 40 %
    :align: center
    :alt: Displaying core (recommended) elements to populate for your activity.

You will see a warning message if any of the activities you are trying to publish are missing core elements:

.. figure:: images/publish-core-missing.png
    :width: 90 %
    :align: center
    :alt: Warning message about some core elements being missing.

You can cancel publishing at this point to go back and review your activities. Ensuring core elements are complete will help avoid errors at the next validation step.

**Data validation**

If you continue to publish, your activity data is checked next using the IATI Validator. This assesses data based on the rules and guidance of the IATI Standard, to make sure it is accessible and useful to data users. 

Activities with validation issues are labelled in a list: 

.. figure:: images/publish-error-feedback.png
    :width: 90 %
    :align: center
    :alt: Feedback displayed on validation errors before publication.

If your activity has errors, click on 'Open in new tab' next to the warning symbol to view it. The activity detail page will open in a new tab.

On the activity detail page, expanding the text box in the top right will display information about the validation errors: 

.. figure:: images/publish-error-detail.png
    :width: 100 %
    :align: center
    :alt: Display of more detail on the validation error(s).

You can often click on individual errors to be taken to the relevant data entry form in IATI Publisher where a correction is needed.

Validation issues are grouped by severity. You can't publish an activity until all critical issues and errors are fixed.

- Critical issues are the most serious. They can stop your activity from appearing in IATI's tools at all.
- Errors usually mean data is missing or invalid. This makes your data harder for others to trust and use.

If you return to the publication process after having made changes to one of your activities, you will be prompted to revalidate (i.e. recheck) your data before continuing:

.. figure:: images/publish-changes-detected.png
    :width: 90 %
    :align: center
    :alt: Revalidating an activity after making changes.

**Data publication**

If no errors are found during the validation step, IATI Publisher will continue to publish your activities. 

You’ll see a confirmation screen once publication has completed: 

.. figure:: images/publish-completed.png
    :width: 90 %
    :align: center
    :alt: Confirmation that your activity data has been published.

Unpublishing activity data
--------------------------
Once published, IATI activities should remain public even after they have finished. You can update and republish your activity data as often as needed, for example to update budgets or end dates.

In some cases, however, activity data needs to be removed from public view. To do this, you can 'unpublish' your activity in IATI Publisher:

.. figure:: images/unpublish-activity.png
    :width: 90 %
    :align: center
    :alt: Click the 'unpublish' button next to an activity on the Activity Data page to unpublish it.

To delete an activity from the IATI Publisher interface completely, select its checkbox in the activity list then click on the trash can icon next to 'Add Activity'.

Deleting permanently removes the activity from IATI Publisher. You will be asked to unpublish the activity first, if applicable.

# Databases

## jos_fmns

* id `int(11)`
* name `varchar(255)`
* about `text`
* group_cn `varchar(255)`
* start_date `date`
* stop_date `date`
* app_due_date `date`
* app_status `tinyint(1)`: 0 = Closed, 1 = Open
* app_event_id `int(11)`
* fmn_event_id `int(11)`
* featured `tinyint(1)`: 0 = No, 1 = Yes
* state `tinyint(1)`: 0 = Unpublished, 1 = Published

### Admin View

For Sponsors, Replicate Authors in Publications (rather than separate page, like Project members)

See https://qubeshub.org/administrator/index.php?option=com_publications&controller=items&task=edit&id=713

## jos_fmns_partner_sponsors

* id `int(11)`
* fmn_id `int(11)`
* partner_id `int(11)`

# People

Grab the FMN people through Group CN member roles for now: QUBES, Partner, Mentor, Participant

# Graphics

Grab logo from Group CN; Sponsor logos from Sponsor CN

# Events

## FMN Event
* Create Event
* Update Event
* Edit Event

## Application Event
* Create Event
* Update Event
* Edit Event
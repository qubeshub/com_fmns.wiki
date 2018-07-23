# Databases

## jos_fmns

* id `int(11)`
* Name `varchar(255)`
* Group CN `varchar(255)`
* Start date `date`
* Stop date `date`
* Application due date `date`
* Application status `tinyint(1)`: 0 = Closed, 1 = Open
* FMN Event ID `int(11)`
* Application Event ID `int(11)`
* Featured `tinyint(1)`: 0 = No, 1 = Yes
* State `tinyint(1)`: 0 = Unpublished, 1 = Published

### Admin View

For Sponsors, Replicate Authors in Publications (rather than separate page, like Project members)

See https://qubeshub.org/administrator/index.php?option=com_publications&controller=items&task=edit&id=713

## jos_fmns_sponsors

* id `int(11)`
* fmnid `int(11)`
* sponsorid `int(11)`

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
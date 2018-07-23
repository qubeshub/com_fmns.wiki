# Database

* id `int(11)`
* Name `varchar(255)`
* Group CN `varchar(255)`
* Sponsor groups CN `varchar(255)`
* Start date `date`
* Stop date `date`
* Application due date `date`
* Application status `tinyint(1)`: 0 = Closed, 1 = Open
* FMN Event ID `int(11)`
* Application Event ID `int(11)`
* Featured `tinyint(1)`: 0 = No, 1 = Yes
* State `tinyint(1)`: 0 = Unpublished, 1 = Published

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
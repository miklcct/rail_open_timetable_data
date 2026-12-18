## [2.4.2] - 2026-12-18
* Fix origin detection on arrival boards

## [2.4.1] - 2026-11-24
* Fix location alias handling

## [2.4.0] - 2026-09-06
* Add two helper functions Date::isBstStartDate() and Date::isClockChangeDate()

## [2.3.0] - 2026-09-06
* Add helper function Date::isBstEndDate()

## [2.2.5] - 2026-09-06
* Fix time zone detection for departures in the repeated hour of autumn BST / GMT change.

## [2.2.4] - 2026-08-24
* Fix permanent departure board failing when an association is added temporarily.

## [2.2.3] - 2026-08-17
* Fix station name sometimes not showing on timetables.

## [2.2.2] - 2026-08-17
* Fix signalling ID filtering for arrival boards.

## [2.2.1] - 2026-08-12
* Fix overtaken call calculation when multiple services depart at the same time.

## [2.2.0] - 2026-08-10
* Allow filtering by signalling ID prefix for departure boards.

## [2.1.0] - 2026-08-10
* Improve the handling of working timetables.

## [2.0.3] - 2026-08-10
* Add some station ordering in the Southeastern network.

## [2.0.2] - 2026-08-10
* Improve station ordering.

## [2.0.1] - 2026-08-10
* When trains call at both at a main station and an inner station, list the main station in the timetable.

## [2.0.0] - 2026-08-09
* List one of the termini as departure board of destination when trains run both
A-B-C and A-C-B

## [2.0.0-beta4] - 2026-08-06
* Implement TOC filtering

## [2.0.0-beta3] - 2026-08-06
* Add Lumo (West Coast) into the TOC list

## [2.0.0-beta2] - 2026-08-05
* Fix the day jump threshold

## [2.0.0-beta1] - 2026-08-05
* A major rewrite, with simplified model and performance improvements

## [1.6.1] - 2026-03-05
* Add Lumo (West Coast)

## [1.6.0] - 2025-11-11
* Add the ability to filter services by TOC

## [1.5.3] - 2024-12-03
* Avoid parsing failure when an unknown CRS is encountered in the fixed link file

## [1.5.2] - 2024-10-25
* Detect night Overground services which run on the repeated hour during autumn
clock change.

## [1.5.1] - 2024-08-28
* Avoid parsing failure when an unknown CRS is encountered in the Z-train file

## [1.5.0] - 2024-05-09
* Add STP into ServiceCall
* Add St Pancras - Bedford station ordering

## [1.4.2] - 2024-08-28
* Avoid parsing failure when an unknown CRS is encountered in the Z-train file

## [1.4.1] - 2024-05-07
* Fix error when there are no services returned

## [1.4.0] - 2024-04-27
* Reduce the number of database calls when loading the departure board.

## [1.3.2] - 2024-03-31
* Assume that a train always stick to the clock at departure regardless of DST
  change en-route.

## [1.3.1] - 2023-05-08
* Add Lewes - Hastings station ordering
* Don't remove the bracketed part of Maesteg (Ewenny Road) in the short name

## [1.3.0] - 2023-01-20
* Add more train categories

## [1.2.6] - 2022-12-22
* Fix permanent timetable in new MongoDB library

## [1.2.5] - 2022-12-22
* PHP 8.2 compatibility in regard to MongoDB and symfony cache

## [1.2.4] - 2022-12-20
* Improve station ordering in arrival mode

## [1.2.3] - 2022-12-19
* Fix station seeding not working properly in arrival mode

## [1.2.2] - 2022-12-19
* Preorder more stations between Clapham Junction and Epsom

## [1.2.1] - 2022-12-02
* Fix a mistake causing crash when generating timetable

## [1.2.0] - 2022-11-30
* Preorder some stations in timetables

## [1.1.1] - 2022-11-15
* Fix filter not working on arrival board

## [1.1.0] - 2022-11-15
* Add `setGeneratedDate` function to complement `getGeneratedDate`

## [1.0.0] - 2022-11-15
* initial release

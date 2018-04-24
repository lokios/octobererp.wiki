Released v 0.3
=================s

- geo code added to attendance
each entity relations attendance record shall have a sub field: geo
 data:{ geo:{latitude:, longitude: , accuracy:, time } }

- Added an outbox admin screen from "QUick links"
  user can sync/ delete all pending entries to be synced

- sync will only retry for 3 times 

- check network state before syncing added

- auto sync added
  whenever we go to post screen/ or projects screen , an auto sync is retries

- projects added to MR entry forms

- bottom tabs made hidden on login screen

- Few other bugfixes and imprevements


Pending
===========
permission checks - server side

attendance entry with geo:
[{"check_in":"24-04-2018  10:04","employee_type":"off","employee_id":860,"employee_name":null,"supplier_name":null,"project_name":null,"created_by":860,"actor_id":860,"deleted_images":[],"EntityRelations_id":122,"project_id":18,"target_type":"attendance","geo":{"latitude":28.5852422,"longitude":77.3991724,"accuracy":23.743000030518,"time":1524544212301},"key":"off_attendance__1524544228386","request_id":"off_attendance__1524544228386"}]

===========
Permissions:

Attendance:  'olabs.oims.attendances',

MR entry : ?

MR entry backdate:?



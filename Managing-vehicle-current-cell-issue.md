Use one vehicle_active_cell key to store vehicles that are online and their current s2_cells

When driver goes online, we first add vehicle-id’s current cell to vehicle_active_cell as well as to the appropriate cell:22018882XXXX

- insert vehicle_id into vehicle_active_cell key and the appropriate cell:220032233XXXXX key
- each time a vehicle’s location changes, we check its current cell and compare it to the vehicle_active_cell key
- if the active cell key is different from current cell, then it means the vehicle has exited the active cell
- if this is the case, initiate a redis transaction to transfer the vehicle from the old cell to the new cell 
- go into the cell that corresponds to the active cell of that vehicle_id and remove the vehicle_id 
- add the vehicle_id to the new cell:222003939XXXX 
- update the vehicle_active_cell of this vehicle_id 
- commit the redis transaction
- should any part of this transaction fail, the active cell of the vehicle_id will revert back to old value
- the vehicle_id will remain in the old cell:2201889XXXXXX and the vehicle_id will not be added to the new cell:2209383737XXXX
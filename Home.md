Welcome to the bearded-dangerzone wiki!

#Branch Descriptions
## Newest (master)
No quad sorting still, but BlockRenderer works now and is updated for the newest cruftlib.

## Old Code
### no_quad_sorting 
Volume rendering with blocking and block removal based on the average voxel value within block. The code in no_quad_sorting was branched at commit e84b490. It is prior to architecture changes made to master branch. There is no quad sorting based on distance from the camera so there are weird rendering artifacts. Also, sometimes slices don't switch but I have not figured out the pattern here. It seems inconsistent.  Slices are only rendered in forward order.

Code in this branch should be compiled and run against cruft.git branch with the same name and branched from commit b105488.

### no_quad_sorting_new_cruftlib
Corrections to no_quad_sorting, and updated to link against newest cruftlib HEAD.
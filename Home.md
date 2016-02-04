Welcome to the bearded-dangerzone wiki!

##Branch Descriptions
### no_quad_sorting (e84b490...)
Volume rendering with blocking and block removal based on the average voxel value within block. The code in no_quad_sorting does not sort quads based on distance from the camera so there are weird rendering artifacts. Also, there is no slice switching in this branch as of this writing.

Code in this branch should be compiled and run against cruft.git branch with the same name and sha1 b105488...
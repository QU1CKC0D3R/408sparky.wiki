Part of this project is to be able to have our robot detect and follow an individual as a personal 'sidekick'. To do this requires some means of allowing the robot to identify one person out of a crowd.

To start, we anticipate a simple solution of following a certain feature, such as a square, that could be taped to the target individual. To do this, we will consider making use of the following feature detection code:

[http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_feature2d/py_feature_homography/py_feature_homography.html](Feature Detection)

This will allow us to start with just a shape detection algorithm that we can then later expand to recognizing things such as facial features.
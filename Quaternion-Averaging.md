The UKF involves finding weighted means of sigma points. Weighted means work great for Euclidean space, but the concept of mean for quaternions is a little bit more involved.

The code for computing quaternion mean is derived from [1]. The theory is described in [2].

More documentation to follow.

## References
1. https://github.com/yashv28/Orientation-Estimation-using-Unscented-Kalman-Filter
2. E. Kraft, "A quaternion-based unscented Kalman filter for orientation tracking," Sixth International Conference of Information Fusion, 2003. Proceedings of the, 2003, pp. 47-54, doi: 10.1109/ICIF.2003.177425 [[link]](https://ieeexplore.ieee.org/document/1257247).
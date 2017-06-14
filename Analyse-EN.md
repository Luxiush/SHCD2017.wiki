##Analysis

### Filter

Let's first replay the `.pcap` file to find test target and determine the noise that must be removed.
![](./img/running01.png)

From the image above we can find our target easily even thought there are many noise far away from the target.However, in order to print the targt point out one by one and find lidar's max distance, we need further filter:
* The first thing we can do is remove the circles in the picture, by **setting the defualt value of `show_state` to `SHOW_STATE_ABOVE`**.
* And then, it is easy to find that the target is in the first quadrant with `y > x`.
* Because the target is relativey far from lidar(>50m), we can neglect the points within 50m.

Images below shows the filter and the range.

| ![](./img/filter_code.png) | ![](./img/target_range.png) |
| -------------------------- | --------------------------- |
| ..                         | ..                          |

### Running snapshots
| ![](./img/running1.png) | ![](./img/running2.png) |
| ----------------------- | ----------------------- |
| ![](./img/running3.png) | ![](./img/running4.png) |

With the filters above, we can greatly remove noise even thought the range that satisfies filter conditions is still relatively big. 
As to the remainning noise which far away from the target are easy deal with.


### Result

![](./img/res.png)

The image above shows the points collected by the filters. Yellow lines are target while blue lines are noise.
* x-axis: frame number, you could view it as time axis.
* y-axis: tan_theta, the value of `y/x` get from `xpoint_y::tan_theta`.
* z-axis: distance, get from `xpoint_t::rad`.


As pointed out in the picture, there is an obviously waving between `2292th` frame and `2488th` frame which means lidar reaches its max distance at these points. Thus, we take the average as the max distance expected: $ (94.1+91.7)/2 = 93m $







It has been a long time since I wrote in English.
My english is not that good, maybe you can click [here]() for a Chinese version. 
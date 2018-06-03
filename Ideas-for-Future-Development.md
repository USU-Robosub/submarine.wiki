## IMU
### Compass
[Basic calibration system](https://github.com/kriswiner/MPU6050/wiki/Simple-and-Effective-Magnetometer-Calibration)
Fixes elliptical response surface to be a sphere, by moving the sensor in a figure 8 pattern.

### Gryo
[Complementary filter to remove drift](https://tutorial.cytron.io/2012/01/10/measuring-tilt-angle-with-gyro-and-accelerometer/) Using a complementary filter will allow getting the direction of gravity (down). This can be used to generate a plane to project the magnetometer vector onto. This will generate a vector that can be used to calculate the heading (and pitch). Combining the heading and down vector gives the sub's orientation in space relative to the earths gravitation and and magnetic fields. Using a [magnetic field calculator](http://www.geomag.nrcan.gc.ca/calc/mdcal-r-en.php?date=2018-06-03&latitude=32.715736&latitude_direction=1&longitude=+117.161087&longitude_direction=-1&grid=on) a path can be planned out using google earth for headings. 
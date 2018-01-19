1. measure distance

* to ground (with camera+trig?) (need to know field of view of the camera)
* to building

2. get values
* attitude
* velocity
* gps
* 

3. controlling quad


4. identify frying pan
* read an image in (different visual conditions)



# Objects

### Camera
###### get
* 2D vector of frying pan to or from center of camera field of view
* distance to ground (using trig and known ground distances)
AND/OR
* 3D position vector of drone with frying pan as the origin
 
### Drone (Drone API object)
###### get
* attitude
* velocity
* gps
###### set
* ? movement controls

## Main
###### has-a
* Camera
* Drone

###### methods
* calculate position (using camera data + other sources if possible/necessary)
* send commands to drone

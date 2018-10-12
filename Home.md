## Architecture

* Technologies: **python** and **postgreSQL** because you like them for this kind of task.
* Framework: **flask**. The code will run on embedded hardware (Nvidia Jetson), so I try to find a lightweight framework
* **Docker**: Use alpine images to reduce the footprint on embedded hardware. <img width="863" alt="screen shot 2018-10-12 at 19 09 32" src="https://user-images.githubusercontent.com/1684807/46883449-5eec8880-ce52-11e8-916c-e27df21a5f4c.png">
* Message Queue: **Mosquitto** was strongly advized in the the instructions.

## Data model
I divided the code in 3 models:
- **Pictures**: picture of a good that may be OK or defect
- **Algorithm**: aka predictive  model. It runs on the same embedded hardware, take the picture in input and in output, predict if the good is OK or defect. Having this data model allows us to track results of different algorithms or different version of the same predictive model.
- **Prediction**: the outcome of an algorithm on a picture.

## Other software design
- **MPC**: the code is divided and grouped according to the Model-View-Controller design pattern. Here we only have a JSOn-API (no HTML, no Javascript), so I named the views `presenters`.

# Tests
Publishing a new message in the queue:
```
mosquitto_pub -t new_prediction -m '{"algorithm": {"name": "DeevioNet","version": "1.0"},"status":"complete","imagePath":"20180907/1536311270718.jpg","imageId":"1536311270718","output":[{"bbox":[1008.8831787109375,280.6226501464844,1110.0245361328125,380.72021484375],"probability":0.9725130796432495,"label":"nail","result":"good"} ]}'
```
Get weak predictions
```
http://localhost:5000/v1/predictions/weak
```
Get last prediction for an imageId
```
http://localhost:5000/v1/predictions/1536311270718
```
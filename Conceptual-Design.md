# Phase2:Conceptual design
List of identified functions 
1. Read the bar code of medicine
2. Recognize the rack
3. Sense the medicine
4. Pick the medicine
5. Display the cost of medicine

### 2.1 Use case diagrams

![](https://user-images.githubusercontent.com/42926679/47152710-1245f900-d2fb-11e8-9674-37fb15a6a8f8.png)

### 2.1 List the associated with each of the functions as indicated in the use case diagram
|Function1|
|---| 
|1. Receives the data|
|2. Moves to the respective rack|
|3. Pick the medicine|

|Function2|
|---|
|1. Read the bar code|
|2. verify weather right or wrong medicine| 
|3. verify the cost|

|Function3|
|---| 
|1. Display the cost|
### 2.2 List the inputs ,outputs of the system and represents black box model
|Inputs|Outputs|
|---|---|
|1.Electricity|1.Fectching Medicine|
|2.Data|2.Display the cost|

![](https://user-images.githubusercontent.com/42926679/47151122-7b773d80-d2f6-11e8-9ce9-0c580710a2c2.png)

## 2.3 Write the glass box representation of the system in terms of functional blocks (represent the material,energy and the data interactions with different colours)

|Function 1|
|---|
|The device has to accept the input barcode and analyse the medicine using the sensor.Read the barcode and choose correct medicine amongst all| 

|Function 2|
|---|
|After choosing the correct medicine pick the medicine from the rack using robotic arm and place it on the collection place provided|

|Function 3|
|---|
|Then the device with the help of wheels moves on the track towards the billing section|

### Task 2.4:Complete the morphological chart by exploring the others alternative means of achieving the functions

|Function|Mean1|Mean2|Mean3|Mean4|
|---|---|---|---|---|
|1.Selection|Key board|Voice command|System|Touch screen|
|2.Movement|On the fixed track|Chain mechanism|Through handle rod in a fixed place|On wheels|
|3.Detection|Number system|Bar code reader|QR scanner|Light sensor|
|4.Medicine fetching|Robotic arm|FAMA drawn|Electromagnetic system|Hook system| 

## Task 2.5.Ideate the solutions for the defined problem definations.

### Concept 1.
![](https://user-images.githubusercontent.com/42926679/47154201-44595a00-d2ff-11e8-8318-9d17a6948e29.png)

### Concept 2.
![](https://user-images.githubusercontent.com/42926679/47154523-2fc99180-d300-11e8-975d-7d49e775918e.png)

### Concept 3.
![](https://user-images.githubusercontent.com/42926679/47154672-964eaf80-d300-11e8-8460-ee7083cf63e6.png)

### Concept 4.
![](https://user-images.githubusercontent.com/42926679/47154951-56d49300-d301-11e8-9109-21f20c711988.png)

## Task 2.6.Concept selection.

## 2.6.1 Assign weightage to each of the objectives.

|Objectives|Weightage|
|---|---|
|Safety|9|
|Affordable|8|
|Portable|7|
|User friendly|5|
|Cost|6|    

## 2.6.2. PUGH Chart.

|Objectives|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|---|---|---|---|---|
|Safe|-|Datum|-|-|
|Affordable|--|Datum|-|+|
|Portable|-|Datum|--|--|
|User friendly|+|Datum|+|-|
|**Cost**|-|Datum|-|++|
|**+Score|+5|Datum|+5|+20|
|**-Score|-38|Datum|-14|-28|
|**Total**|-33|Datum|-3|-8|

| The best concept selected is **Design Concept 2**|
|---|
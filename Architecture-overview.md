# Architecture overview

Some illustrations from this [Google presentation](https://docs.google.com/presentation/d/1WtHfwOgWmY4JE5XROZdFULP40hgIgMo1qKvqq258ySI/edit#slide=id.g1216cbe5e36_0_62) 

## Divison into zones

![image](https://user-images.githubusercontent.com/4224894/167107185-81b7e386-8349-4230-b14a-4ac36db39741.png)

## Transfer of data

All transfers is done over secured encrypted channel (https:) and data being transferred is itself crypt4gh encrypted. Data is proxied directly all the way to TSD before being store directly to disk, there are no temporary storage of data inbetween.

![image](https://user-images.githubusercontent.com/4224894/167107530-449218aa-a63c-43cf-b298-68826205096c.png)

## Inter service communication

The main communication between micro services, across the zones and internally in a zone, are through AMQP messaging (amqps:).

![image](https://user-images.githubusercontent.com/4224894/167107685-b12e5615-3945-414c-83db-1e7dc2ccf98f.png)


## Data encryption

![image](https://user-images.githubusercontent.com/4224894/167109366-45af5273-ce54-4847-a4cc-9931232f013a.png)

<img src="https://user-images.githubusercontent.com/4224894/177732353-32261164-a505-4dba-bd6d-4f1f8513803a.jpg" alt="drawing" width="1000"/>


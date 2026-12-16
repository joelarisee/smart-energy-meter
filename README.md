# Smart energy meter with on-device appliance detection

A four-person undergraduate project at TKM College of Engineering. One meter on the mains supply estimates what individual appliances are using, with no sensor on each plug.

![ESP32 prototype measuring mains voltage, current, power and energy](images/hardware_prototype.jpg)

## How it works

1. Voltage and current sensors feed an ESP32, which calculates power.
2. A small neural network on the ESP32 detects whether the fridge is on or off.
3. Readings go over Wi-Fi to a Flask and PostgreSQL backend, using MQTT with TLS.
4. A larger model in the cloud estimates each appliance's power for a web dashboard.

![Data flow from the sensors to the dashboard](images/system_flow.png)

The dashboard shows voltage, current, power and energy:

![Dashboard showing 223.5 V, 0.41 A and 83 W](images/live_dashboard.png)

## Results

The models were trained and tested on iAWE, a public dataset of energy use in an Indian home.

| Model | Appliance | Precision | F1 score | Accuracy |
| --- | --- | --- | --- | --- |
| INT8 1D CNN, TensorFlow Lite Micro | Fridge on/off | 0.87 | 0.83 | 0.82 |
| CNN, bidirectional LSTM and attention | Fridge | 0.853 | 0.864 | Not reported |
| CNN, bidirectional LSTM and attention | Air conditioner | 0.891 | 0.906 | Not reported |

Edge model, fridge on/off:

![Predicted and true fridge state](images/edge_model_fridge_on_off.png)

Cloud model, air conditioner:

![Predicted and true air conditioner power](images/air_conditioner_prediction.png)

## Limits

The cloud model detects when an appliance runs better than it estimates exact watts. The hardware is a breadboard prototype.

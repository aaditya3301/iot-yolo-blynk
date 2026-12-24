# IoT YOLO and Blynk demo

An ESP8266 sketch and Python/OpenCV prototype for local object-detection logging. The Python experiment uses existing YOLOv3 model files and serial output; Blynk and email alerts are optional integrations.

## Structure

- `Blink/`: ESP8266 sketch and example secrets header.
- `yolo_exp/`: Python prototype, model configuration, classes and requirements.

Install Python dependencies with `pip install -r requirements.txt` from `yolo_exp/`. Use your own locally configured secrets header for the ESP8266, and a gitignored `.env` for Python settings. External Blynk and email alerts default off; enable them only in a consented environment with explicitly configured, restricted credentials and approved recipient. Do not collect or distribute identifiable camera recordings without consent. Rotate previously exposed Wi-Fi, Blynk and email credentials.

Hardware and models are not validated by this review.

# Powerpuff-girls
Intelligent Powered Exoskeleton for Movement Assistance &amp; Rehabilitation
1. Sensor Integration Module

# sensor_module.py
import numpy as np

class EMGSensor:
    def read(self):
        # Simulate EMG signal between 0 and 1
        return np.random.rand(8)  # 8 EMG channels

class IMUSensor:
    def read(self):
        # Simulate IMU: [accel_x, accel_y, accel_z, gyro_x, gyro_y, gyro_z]
        return np.random.randn(6)

class ForceSensor:
    def read(self):
        # Simulate ground reaction force (GRF) in Newtons
        return np.random.uniform(0, 100)


---

2. Gait Recognition using ML (Pre-trained model placeholder)

# gait_recognition.py
import numpy as np
from sklearn.externals import joblib

class GaitClassifier:
    def _init_(self, model_path='gait_model.pkl'):
        self.model = joblib.load(model_path)

    def predict_gait_phase(self, emg_data, imu_data):
        feature_vector = np.concatenate((emg_data, imu_data))
        return self.model.predict([feature_vector])[0]

> ⚠ You’d need to train and export a model beforehand. For example:
Use a CNN-LSTM in PyTorch or Keras → Export with joblib.dump(model, 'gait_model.pkl')




---

3. Actuation Control System

# actuator_control.py
class ServoActuator:
    def _init_(self, joint_name):
        self.joint_name = joint_name
        self.current_angle = 0

    def move_to(self, target_angle):
        print(f"[{self.joint_name}] Moving to {target_angle}°")
        self.current_angle = target_angle


---

4. Safety Monitoring System

# safety_module.py
class SafetySystem:
    def _init_(self):
        self.fall_threshold = 30  # Example tilt angle

    def check_fall(self, imu_data):
        tilt_angle = abs(imu_data[0])  # Simplified tilt check
        if tilt_angle > self.fall_threshold:
            print("⚠ FALL DETECTED! Locking joints.")
            return True
        return False


---

5. Main Control Loop

# main_exoskeleton.py
from sensor_module import EMGSensor, IMUSensor, ForceSensor
from actuator_control import ServoActuator
from gait_recognition import GaitClassifier
from safety_module import SafetySystem
import time

# Initialize modules
emg_sensor = EMGSensor()
imu_sensor = IMUSensor()
force_sensor = ForceSensor()

hip_motor = ServoActuator("Hip")
knee_motor = ServoActuator("Knee")
ankle_motor = ServoActuator("Ankle")

gait_ai = GaitClassifier()
safety = SafetySystem()

def control_loop():
    while True:
        emg = emg_sensor.read()
        imu = imu_sensor.read()
        force = force_sensor.read()

        # Safety check
        if safety.check_fall(imu):
            hip_motor.move_to(0)
            knee_motor.move_to(0)
            ankle_motor.move_to(0)
            break  # Emergency stop

        # Gait phase prediction
        gait_phase = gait_ai.predict_gait_phase(emg, imu)
        print(f"Gait Phase: {gait_phase}")

        # Control logic based on gait phase
        if gait_phase == "swing":
            hip_motor.move_to(30)
            knee_motor.move_to(45)
            ankle_motor.move_to(15)
        elif gait_phase == "stance":
            hip_motor.move_to(0)
            knee_motor.move_to(15)
            ankle_motor.move_to(0)

        time.sleep(0.1)  # 100ms loop

if _name_ == "_main_":
    try:
        control_loop()
    except KeyboardInterrupt:
        print("Shutting down safely.")


---

Optional: EHR/Data Logging Module

# data_logger.py
import json
from datetime import datetime

def log_data(data):
    with open("session_log.json", "a") as f:
        entry = {"timestamp": datetime.now().isoformat(), **data}
        f.write(json.dumps(entry) + "\n")


# Smart and Compact Prosthetic Hand

A Raspberry Pi 4B prototype that explores two ways to control a prosthetic hand. Offline voice commands target individual fingers or the whole hand. The EMG demo uses forearm signal voltage to request a whole-hand movement.

## Project Demonstration

[▶ Watch Smart Prosthetic Hand Demonstration](./Smart_Prosthetic_Hand_Demo.mp4)

The demonstration includes:
- Offline voice-controlled finger movements
- EMG-based hand opening and closing
- Real-time prototype operation

## Voice commands

The original Python recogniser uses Vosk with 16 kHz mono audio. It recognises 12 commands, including `open thumb`, `close little finger` and `open hand`. The script prints the requested action. The reconstructed Raspberry Pi controller adds servo control.

## EMG signal processing

The feature extractor takes 200 samples per window and calculates mean absolute value, root mean square, variance, waveform length and zero crossings. It centres the signal before counting zero crossings.

## Reported model performance

| Metric | Recorded value |
| --- | --- |
| Classifier | Random Forest |
| Validation method | 5-fold GroupKFold |
| Participants in the report | 24 |
| Total EMG windows | 5,773 |
| Contraction windows | 2,929 |
| Relaxation windows | 2,844 |
| Classification accuracy | 62.03% |

These figures come from `show_emg_accuracy.py`, which prints stored results. The training data and evaluation code are unavailable for independent verification. The accuracy refers to classifying EMG windows, not to successful grasps.

## Software packages

- `Prosthetic_Hand_GitHub_Lite.zip` contains the original voice recogniser, EMG feature extractor, general model file and results script. The Vosk speech model must be installed separately.
- `Prosthetic_Hand_RaspberryPi_Deployment.zip` contains a reconstructed five-servo controller and a separate ADS1115 voltage threshold demo. The demo uses three consecutive readings to confirm a command. It does not run the trained Random Forest.

## Test without hardware

Extract the Raspberry Pi package and run these commands from the directory containing `raspberry_pi`.

```bash
cd raspberry_pi
python3 -m unittest
python3 emg_demo.py
```

The demo uses synthetic voltages and prints `close` followed by `open`. The reconstructed controller has passed offline logic tests. Its operation on the physical hand remains unverified.

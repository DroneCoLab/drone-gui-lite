# drone-gui-lite

A desktop map viewer (PyQt5) for the simulated drones in
[drone-sim-lite](https://github.com/DroneCoLab/drone-sim-lite). It shows every
drone on a live map and includes:

- a **Scene Builder** for placing simulated people and objects on the map
- a **simulated downward-facing camera** per drone, streamed over MQTT
  (`VIDEO_STREAM/<colour>/frame`), for computer-vision work

It is a lightweight snapshot of the DroneResponse map GUI.

## Quick start

Clone this repository next to `drone-sim-lite`, and start the simulator as
described there. Then:

```bash
cd ~/drone-gui-lite
source ~/drone-sim-lite/.venv/bin/activate
pip install -r requirements.txt
python dronemap.py
```

The full walkthrough is in drone-sim-lite's
[guide 5](https://github.com/DroneCoLab/drone-sim-lite/blob/main/docs/05-new-gui.md).
WSL2 users: see `readme-wsl.txt` if Qt fails to start.

## License

MIT, see [LICENSE](LICENSE).

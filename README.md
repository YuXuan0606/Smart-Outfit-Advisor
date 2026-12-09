# WID3010 Autonomous Robot — Group 15 
## Smart Outfit Advisor for Everyday Scenarios

This ZIP folder contains the ROS workspace and source code that fulfill **Question 2** and **Question 3**.

---

## File Structure

```
~/catkin_ws/
└── src/
    └── outfit_advisor/
        ├── scripts/
        │   ├── google_stt.py              # Speech-to-Text node
        │   ├── yolo_outfit_detector.py    # Person detection node (YOLOv8)
        │   ├── gemini_llm.py              # Multimodal LLM reasoning node
        │   └── google_tts.py              # Text-to-Speech node
        ├── package.xml
        ├── README.md
        └── CMakeLists.txt

```

---

## Question 2 — ROS Workspace Setup (Fulfilled)

- Ubuntu 20.04 LTS booted on the Juno robot.
- Workspace folder created at `~/catkin_ws/`.
- Turned into a catkin workspace using `catkin_make`.
- Auto-loaded in every new terminal via `~/.bashrc`:
  ```bash
  source ~/catkin_ws/devel/setup.bash
  ```

---

## Question 3 — ROS Application Development (Fulfilled)

- Custom ROS package `outfit_advisor` created with `rospy`, `std_msgs`, `sensor_msgs`.
- Four Python nodes developed, each tied to a specific AI technique (STT, YOLOv8, Gemini 2.5 Flash, gTTS).
- Seven ROS topics defined for inter-node communication.
- Each script has a header docstring describing its purpose, ROS topics, and example input/output.
- All scripts registered in `CMakeLists.txt` via `catkin_install_python`.
- Unit testing of every node and end-to-end testing of all use-case scenarios passed successfully.

Full technical details, ROS graph, node/topic tables, and launch manual are documented in the project report.

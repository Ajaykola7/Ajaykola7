### Ajay Kola

AI engineer with an M.S. in Robotics (University at Buffalo). I build LLM agents and the tooling around them (tool layers, safety checks, evals), and I work on classic robotics: state estimation, motion planning and control.

Every number in these READMEs comes from running the code.

**Looking for:** AI engineering roles, and founders who need a technical co-founder for an AI or robotics product. The fastest way to reach me is [LinkedIn](https://linkedin.com/in/ajaykola7).

**AI engineering**

| Repo | What it shows |
|---|---|
| [robot-agent-evals](https://github.com/Ajaykola7/robot-agent-evals) | An LLM agent drives a simulated warehouse robot through tool calls, with a safety layer, a human-approval tool and a scored eval suite. A reference planner solves 12/12 scenarios; a naive driver solves 3/12 and trips the safety layer 10 times. |
| [robot-mcp-server](https://github.com/Ajaykola7/robot-mcp-server) | A Model Context Protocol server, written from the spec with the standard library only, that lets a model operate a pick-and-place robot. Every motion passes workspace, keep-out-zone and e-stop checks first. |
| [llm-eval-stats](https://github.com/Ajaykola7/llm-eval-stats) | Statistics for evals: confidence intervals, paired tests, clustered standard errors and power analysis. Shows why a 5-point gap on 200 items is usually noise. |
| [rag-retrieval-bench](https://github.com/Ajaykola7/rag-retrieval-bench) | BM25, dense and hybrid retrieval scored on 118 labelled questions, with a paired bootstrap. The hybrid tops the table, but no method can be shown to beat plain BM25. |
| [transformer-from-scratch](https://github.com/Ajaykola7/transformer-from-scratch) | A GPT-style transformer in NumPy with hand-written backprop, checked against finite differences and PyTorch. Learns to sort 8-digit lists, getting 1,000 of 1,000 held-out lists right. |

**Machine vision and computer vision**

| Repo | What it shows |
|---|---|
| [vision-guided-pick-place](https://github.com/Ajaykola7/vision-guided-pick-place) | A simulated SCARA cell with two cameras: calibration, part finding and grip correction. The upward camera cuts median placement error from 0.60 mm to 0.018 mm. |
| [gasket-inspection](https://github.com/Ajaykola7/gasket-inspection) | Measures die-cut gaskets from a simulated backlit image. On 1,400 new parts, 1 of 700 bad ones escaped and no good ones were rejected. Includes a gauge R&R study. |
| [camera-calibration-from-scratch](https://github.com/Ajaykola7/camera-calibration-from-scratch) | Zhang's calibration in NumPy, matching OpenCV. Shows that a low reprojection error can hide a wrong focal length. |
| [marker-pose-estimation](https://github.com/Ajaykola7/marker-pose-estimation) | ArUco marker detection and 3D pose with sub-pixel corners, compared with OpenCV's detector, including where OpenCV wins. |
| [surface-defect-detection](https://github.com/Ajaykola7/surface-defect-detection) | A contrast rule, a model of good parts only, and a small CNN, compared at 1% false rejects on simulated surfaces. |

**Robotics**

| Repo | What it shows |
|---|---|
| [ekf-slam-2d](https://github.com/Ajaykola7/ekf-slam-2d) | EKF-SLAM from scratch. Over 50 seeded runs it cuts position error from 2.84 m (odometry) to 0.13 m, with known and unknown data association. |
| [motion-planning-cpp](https://github.com/Ajaykola7/motion-planning-cpp) | Header-only C++17 planners: A*, Dijkstra, RRT, RRT* and path smoothing, tested with GCC and Clang under AddressSanitizer and UBSan. |
| [path-tracking-control](https://github.com/Ajaykola7/path-tracking-control) | Pure pursuit, Stanley and LQR on a bicycle model with steering limits, benchmarked across paths, speeds and sensor noise. |
| [arm-kinematics](https://github.com/Ajaykola7/arm-kinematics) | Forward kinematics, Jacobian and inverse kinematics for a UR5. Solves 99.8% of 1,000 random reachable poses within 20 restarts. |
| [warehouse-mapf](https://github.com/Ajaykola7/warehouse-mapf) | Multi-robot path finding: optimal Conflict-Based Search against fast prioritized planning, benchmarked on a warehouse map. |

**Stack:** Python, C++, PyTorch, FastAPI, Anthropic / OpenAI / Gemini APIs, MCP, ROS, OpenCV, Docker, Linux

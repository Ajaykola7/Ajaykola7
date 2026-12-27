### Ajay Kola

AI engineer with an M.S. in Robotics (University at Buffalo). I build LLM agents and the tooling around them (tool layers, safety checks, evals), and I work on classic robotics: state estimation, motion planning and control.

Every number in these READMEs comes from running the code.

**Looking for:** machine vision, robotics and AI engineering roles. The fastest way to reach me is [LinkedIn](https://linkedin.com/in/ajaykola7).

**AI engineering**

| Repo | What it shows |
|---|---|
| [robot-agent-evals](https://github.com/Ajaykola7/robot-agent-evals) | An LLM agent drives a simulated warehouse robot through tool calls, with a safety layer, a human-approval tool and a scored eval suite. A reference planner solves 12/12 scenarios; a naive driver solves 3/12 and trips the safety layer 10 times. |
| [robot-mcp-server](https://github.com/Ajaykola7/robot-mcp-server) | A Model Context Protocol server, written from the spec with the standard library only, that lets a model operate a pick-and-place robot. Every motion passes workspace, keep-out-zone and e-stop checks first. |
| [llm-eval-stats](https://github.com/Ajaykola7/llm-eval-stats) | Statistics for evals: confidence intervals, paired tests, clustered standard errors and power analysis. Shows why a 5-point gap on 200 items is usually noise. |
| [rag-retrieval-bench](https://github.com/Ajaykola7/rag-retrieval-bench) | BM25, dense and hybrid retrieval scored on 118 labelled questions, with a paired bootstrap. The hybrid tops the table, but no method can be shown to beat plain BM25. |
| [transformer-from-scratch](https://github.com/Ajaykola7/transformer-from-scratch) | A GPT-style transformer in NumPy with hand-written backprop, checked against finite differences and PyTorch. Learns to sort 8-digit lists, getting 1,000 of 1,000 held-out lists right. |
| [llm-serving-stack](https://github.com/Ajaykola7/llm-serving-stack) | A server for a language model from the socket up: streaming HTTP, continuous batching, cancellation and a waiting line that refuses instead of stalling. Decoding 16 requests together serves 2,971 tokens a second, against 577 one at a time. |
| [constrained-decoding](https://github.com/Ajaykola7/constrained-decoding) | Makes a model's output always fit a JSON schema, with a regex engine, a schema compiler and token masking written from scratch. All 12,000 constrained answers are valid and the check takes 0.5% of generation time; it also shows that a valid answer is not always a right one. |
| [vector-search-from-scratch](https://github.com/Ajaykola7/vector-search-from-scratch) | An inverted file, product quantization and an HNSW graph in NumPy. On 100,000 story embeddings the graph finds 97.6% of the true nearest neighbours with 739 distances per query instead of 100,000. |

**AI models, written from scratch**

| Repo | What it shows |
|---|---|
| [llm-inference-engine](https://github.com/Ajaykola7/llm-inference-engine) | What sits between a trained model and a served answer: a key-value cache, continuous batching, prefix reuse and speculative decoding. The cache makes long generations 4.5 times faster, and continuous batching cuts the wait for a first token from 0.5 to 1.3 s down to 0.01 to 0.12 s. |
| [llm-quantization](https://github.com/Ajaykola7/llm-quantization) | Round to nearest, GPTQ, AWQ and SmoothQuant applied to one GPT, from 8 bits down to 2. At 4 bits GPTQ costs 0.6% in perplexity for a file 7 times smaller. |
| [mixture-of-experts-lm](https://github.com/Ajaykola7/mixture-of-experts-lm) | A language model that sends each token to 2 of 8 experts. It beats the dense model that does the same work per token (loss 1.468 against 1.519); without the balancing losses, 15 of 48 experts go almost idle. |
| [preference-tuning](https://github.com/Ajaykola7/preference-tuning) | Teaching a model from noisy preference picks four ways: fine-tuning, DPO, a reward model with a policy gradient, and best-of-n. A simulated reader prefers the reward-model policy's stories to the starting model's 93% of the time. |
| [diffusion-from-scratch](https://github.com/Ajaykola7/diffusion-from-scratch) | DDPM and flow matching trained on equal terms, with classifier-free guidance. Flow matching is better at every sampling budget, most of all with few steps. |
| [lora-from-scratch](https://github.com/Ajaykola7/lora-from-scratch) | LoRA compared on equal terms with full fine-tuning, on a GPT taught to write Pig Latin. Rank 8 trains 3.6% of the model's values and takes the loss from 7.77 to 1.36, where training everything reaches 0.92; on 1% of the text LoRA wins, 1.60 against 2.25. |
| [sparse-autoencoder-features](https://github.com/Ajaykola7/sparse-autoencoder-features) | Sparse autoencoders that rewrite a GPT's internal activations as a few features. With 4,096 features and 32 active per token the model's loss moves from 1.651 to 1.699, and swapping one token's feature moves the next prediction 19% of the way to the other token's, against 3 to 5% for random directions. |

**Machine vision and computer vision**

| Repo | What it shows |
|---|---|
| [vision-guided-pick-place](https://github.com/Ajaykola7/vision-guided-pick-place) | A simulated SCARA cell with two cameras: calibration, part finding and grip correction. The upward camera cuts median placement error from 0.60 mm to 0.018 mm. |
| [gasket-inspection](https://github.com/Ajaykola7/gasket-inspection) | Measures die-cut gaskets from a simulated backlit image. On 1,400 new parts, 1 of 700 bad ones escaped and no good ones were rejected. Includes a gauge R&R study. |
| [camera-calibration-from-scratch](https://github.com/Ajaykola7/camera-calibration-from-scratch) | Zhang's calibration in NumPy, matching OpenCV. Shows that a low reprojection error can hide a wrong focal length. |
| [marker-pose-estimation](https://github.com/Ajaykola7/marker-pose-estimation) | ArUco marker detection and 3D pose with sub-pixel corners, compared with OpenCV's detector, including where OpenCV wins. |
| [surface-defect-detection](https://github.com/Ajaykola7/surface-defect-detection) | A contrast rule, a model of good parts only, and a small CNN, compared at 1% false rejects on simulated surfaces. |

**Vision models, written from scratch**

| Repo | What it shows |
|---|---|
| [nerf-from-scratch](https://github.com/Ajaykola7/nerf-from-scratch) | NeRF and an Instant-NGP-style hash grid, checked against a ray tracer's exact depth. The hash grid reaches 31.5 dB in 8 minutes against 29.9 dB in 14, and the depth check exposes a see-through floor that the pictures hide. |
| [self-supervised-depth](https://github.com/Ajaykola7/self-supervised-depth) | Depth from a single photo, learned from stereo pairs with no depth labels. Scored against LiDAR on a KITTI road it never saw: 13.4% relative error. |
| [optical-flow-network](https://github.com/Ajaykola7/optical-flow-network) | A RAFT-style optical flow network trained on synthetic scenes. 0.60 px error against 2.67 px for OpenCV's best on new scenes, with an honest account of where it loses on real driving footage. |
| [click-to-segment](https://github.com/Ajaykola7/click-to-segment) | Click on an object to get its outline, click again to correct it. Reaches 90% overlap in about 1.5 clicks, against about 7 for GrabCut. |
| [vision-transformer-study](https://github.com/Ajaykola7/vision-transformer-study) | A Vision Transformer and a ResNet of the same size on Tiny ImageNet. The ResNet wins 52.6% to 43.8%, but with its patches shuffled the transformer keeps 29.9% where the ResNet falls to 4.7%. |
| [interactive-colorization](https://github.com/Ajaykola7/interactive-colorization) | Colours black-and-white photos and lets you correct the result with clicks, with a browser demo. Ten colour hints halve the colour error. |

**Robotics**

| Repo | What it shows |
|---|---|
| [ekf-slam-2d](https://github.com/Ajaykola7/ekf-slam-2d) | EKF-SLAM from scratch. Over 50 seeded runs it cuts position error from 2.84 m (odometry) to 0.13 m, with known and unknown data association. |
| [motion-planning-cpp](https://github.com/Ajaykola7/motion-planning-cpp) | Header-only C++17 planners: A*, Dijkstra, RRT, RRT* and path smoothing, tested with GCC and Clang under AddressSanitizer and UBSan. |
| [path-tracking-control](https://github.com/Ajaykola7/path-tracking-control) | Pure pursuit, Stanley and LQR on a bicycle model with steering limits, benchmarked across paths, speeds and sensor noise. |
| [arm-kinematics](https://github.com/Ajaykola7/arm-kinematics) | Forward kinematics, Jacobian and inverse kinematics for a UR5. Solves 99.8% of 1,000 random reachable poses within 20 restarts. |
| [warehouse-mapf](https://github.com/Ajaykola7/warehouse-mapf) | Multi-robot path finding: optimal Conflict-Based Search against fast prioritized planning, benchmarked on a warehouse map. |

**Robotics: SLAM, estimation and control**

| Repo | What it shows |
|---|---|
| [lidar-slam-cpp](https://github.com/Ajaykola7/lidar-slam-cpp) | 3D LiDAR SLAM in C++17 with no libraries. On a 694 m KITTI drive it drifts 0.31% and ends 7 cm from where it should after closing the loop. |
| [stereo-visual-slam](https://github.com/Ajaykola7/stereo-visual-slam) | Stereo visual SLAM in NumPy on OpenCV features, with bundle adjustment and loop closure. Average position error 0.6 m on the same KITTI drive. |
| [ros2-navigation-stack](https://github.com/Ajaykola7/ros2-navigation-stack) | Localization, planning and predictive control among walking people, with ROS 2 nodes. 197 of 200 simulated trips succeed, against 180 for a planned path with pure pursuit. |
| [gnss-imu-fusion](https://github.com/Ajaykola7/gnss-imu-fusion) | An error-state Kalman filter for GPS and IMU on a real KITTI drive. A no-sliding constraint cuts the error during GPS outages about 9 times, from 58 m to 6.5 m. |
| [multi-target-tracking](https://github.com/Ajaykola7/multi-target-tracking) | About ten targets in clutter, with probabilistic data association and a filter that notices turns. Tracking error (OSPA) 9.15 m against 11.05 m for nearest-neighbour association. |
| [quadrotor-control](https://github.com/Ajaykola7/quadrotor-control) | Geometric SE(3) control with flatness feed-forward and minimum-snap planning. Holds a figure eight within 5 cm at 8 m/s, where a cascaded PID cannot follow. |
| [trajectory-optimization](https://github.com/Ajaykola7/trajectory-optimization) | Cart-pole and acrobot swing-up with iLQR, DDP and direct collocation under motor limits, then LQR and MPC tracking on a system that is not quite the model. |
| [manipulator-dynamics](https://github.com/Ajaykola7/manipulator-dynamics) | Dynamics of a 7-joint arm from first principles. An adaptive controller tracks 15 times closer than computed torque when the payload is unknown. |
| [pursuit-evasion-game](https://github.com/Ajaykola7/pursuit-evasion-game) | The homicidal chauffeur differential game: solved numerically, played by hand-made strategies, and learned by self-play. The solved game shows how exploitable each learned player is. |

**Stack:** Python, C++, PyTorch, FastAPI, Anthropic / OpenAI / Gemini APIs, MCP, ROS, OpenCV, Docker, Linux

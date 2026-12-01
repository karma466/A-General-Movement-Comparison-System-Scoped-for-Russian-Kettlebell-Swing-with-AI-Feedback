A General Movement-Comparison System, Scoped for the Russian Kettlebell Swing, with AI Feedback

Final Year Project, BEng Electronic and Computer Engineering (LM118), University of Limerick. Supervisor: Bob Strunz

Overview

Many people train alone, without a coach watching every rep, so form errors are easy to miss. In the kettlebell swing, the most common ones are rounding the back, squatting instead of hinging, and lifting the bell with the arms.

This project aims to build a system that compares a trainee's movement against a reference movement and gives joint-specific feedback. A reference user uploads a video of the movement done well, and a trainee uploads a video of their own attempt. The system is being developed and validated on the two-handed Russian kettlebell swing, with the goal of supporting other movements later.

How it works
Pose estimation. MediaPipe and BlazePose detect 33 body landmarks in each frame of both videos.
Joint angles. The landmarks are converted into joint-angle time series, so the comparison does not depend on body size or camera distance.
Dynamic Time Warping (DTW). The two joint-angle sequences are aligned, even when the movements are done at different speeds, producing an overall similarity score and per-joint deviations.
AI feedback. A large language model (LLM) translates the measured deviations into short, practical feedback, such as "Bend your left knee a little more." The LLM only translates measured results; it does not judge the movement itself.

The system works on uploaded videos and does not provide real-time feedback.

Project status
Stage	Work	Timeline	Status
1	Research and setup	Sep–Oct 2026	Complete
2	Pose extraction	Nov 2026	Planned
3	DTW core	Dec 2026–Jan 2027	Planned
4	AI feedback	Feb–Mar 2027	Planned
5	Evaluation	Mar–Apr 2027	Planned

The interim report covering research and design was submitted in October 2026. Code will be added here as each stage is developed.

Tech stack
Python
MediaPipe and BlazePose (pose estimation)
Dynamic Time Warping
Large language model API (feedback generation)
Author

Arun Jose LinkedIn
# Benjamin Soria

<img src="assets/headshot.png" align="right" width="200" alt="Benjamin Soria">

[LinkedIn](https://www.linkedin.com/in/benjamin-soria00/) · [Email](mailto:bsoria@alum.mit.edu)

I'm the co-founder and CTO of Tangible Robots, a robot foundation model company. A few hours after my final undergraduate exam, I boarded a flight to San Francisco to start it.

I earned my S.B. in Electrical Engineering and Computer Science, with a minor in Mechanical Engineering and the NEET certificate in Autonomous Machines, from MIT in 2025. I started in mechanical engineering, pairing mechanics and controls with computer vision and machine learning. After building a fully autonomous robot in my design course, I wanted to know what it would take to move from robots that rely on a known map to ones that handle the messy real world, so I switched to EECS. As an undergraduate, I studied pretrained video prediction models as reward signals in the [Learning and Intelligent Systems Group](https://lis.csail.mit.edu/) with Profs. Leslie Pack Kaelbling and Tomás Lozano-Pérez, mentored by [Aditya Agarwal](https://skymanaditya1.github.io/), and built an aquatic test bed for a robotic sea turtle in Prof. Daniela Rus's [Distributed Robotics Lab](https://danielarus.csail.mit.edu/).

**Research interests:** Rich, diverse datasets at the scale of language and video don't exist for robotics. I'm interested in off-robot supervision: improving robot performance with signals that don't come from robot demonstrations, such as pretrained video models, egocentric human video, and the failures that automated evaluation turns up. I'm also interested in safety guardrails that span the whole robot stack (hardware, software and learned policies), so robots can work safely around people.

## Research and projects

<table>
<tr>
<td width="35%"><img src="assets/lis-language-table.png" alt="Language-Table task with expert demonstration and predicted frames"></td>
<td>
<b>Video prediction models as reward signals for RL</b><br>
<b>Benjamin Soria</b>, mentored by Aditya Agarwal; advised by Leslie Pack Kaelbling and Tomás Lozano-Pérez<br>
<i>MIT CSAIL Learning and Intelligent Systems Group, May – Dec 2024</i><br>
<a href="papers/soria-2024-video-prediction-rewards-slides.pdf">Slides</a> / <a href="https://github.com/Benjamin-So/diffusion-language">Code</a>
<p>Can a pretrained video prediction model stand in for a hand-written reward? I reproduced Diffusion Reward on MetaWorld and Adroit, then extended it to Google's Language-Table, collecting 90 expert demonstrations across 7 text-defined tasks and training the VQ-GAN, video model and RL policy. A PCA of encoded frames explained the near-zero success: frames cluster by task only when distinctive objects cue the task. I then benchmarked 6 text-and-image-to-video models on robot scenes.</p>
</td>
</tr>
<tr>
<td width="35%"><img src="assets/controlnet-pca.png" alt="ControlNet outputs for PCA-reduced datasets compared with the baseline"></td>
<td>
<b>Modifying Datasets for ControlNets Using PCA</b><br>
<b>Benjamin Soria</b>, Mahdi Abdallah<br>
<i>MIT 6.8301 Advances in Computer Vision (U/G), Spring 2024</i><br>
<a href="papers/soria-abdallah-2024-controlnet-pca.pdf">Paper</a>
<p>Can a small, compressed dataset stand in for a large one? We compressed 1K, 5K and 10K conditioning images to 20 principal components and compared the ControlNets trained on them with one trained on 49.5K unprocessed images. The 1K model had the best FID (71 vs. 101 for the baseline) and SSIM. I trained and evaluated the 1K and baseline models.</p>
</td>
</tr>
<tr>
<td width="35%"><img src="assets/racecar.jpeg" alt="RSS autonomous racecar"></td>
<td>
<b>Autonomous Racecar</b> (control and motion-planning lead)<br>
Alazar Lemma, <b>Benjamin Soria</b>, Caden Moore, Henry Heiberger, Vittal Thirumalai<br>
<i>MIT 6.4200 Robotics: Science and Systems, Spring 2023</i><br>
Reports: <a href="papers/rss-2023-lab3-wall-following-report.pdf">Wall following</a> / <a href="papers/rss-2023-lab5-localization-report.pdf">Localization</a> / <a href="papers/rss-2023-lab6-path-planning-report.pdf">Path planning</a> · Briefings: <a href="https://docs.google.com/presentation/d/18cQlIIh_iuDbaxRWWokmokcoD_mIci4U-fR9mZMOGMY/present">Visual servoing</a> / <a href="https://docs.google.com/presentation/d/1r2gFwLRc3xfAetviI-AXy2fbz5Os1iJwkkkNg9rWM4I/present">Final challenge</a> · Code: <a href="https://github.com/Benjamin-So/localization">Localization</a> / <a href="https://github.com/Benjamin-So/path_planning">Path planning</a>
<p>A full ROS autonomy stack on a 1/10-scale car. I wrote the team's wall-following controller (lidar outlier rejection, linear-regression wall fit, PID) and its pure-pursuit controllers for parking and trajectory following, and led the experimental evaluation of our Monte Carlo localization. The car combined these with A* and RRT* planners to race 200 m and navigate a mini-city.</p>
</td>
</tr>
<tr>
<td width="35%"><img src="assets/overtones-poster.jpg" alt="Presenting the overtones poster"></td>
<td>
<b>Changing Overtone Structures in Resonant Tines</b><br>
<b>Benjamin Soria</b><br>
<i>MIT 2.671 Measurement and Instrumentation, Spring 2023 · Poster at the 2.671 Symposium</i><br>
<a href="papers/soria-2023-overtones-resonant-tines.pdf">Paper</a> / <a href="papers/soria-2023-overtones-poster.pdf">Poster</a>
<p>Music-box makers tune tines by shortening them and adding mass to the tip. With a force sensor, a microphone and FFT analysis, I showed that a loaded tine keeps its overtone frequencies but not their relative intensities, so its timbre changes.</p>
</td>
</tr>
<tr>
<td width="35%"><img src="assets/ronnie-gripper.gif" alt="Force-sensing rack-and-pinion gripper closing"></td>
<td>
<b>Ronnie, a Fully Autonomous Competition Robot</b><br>
<b>Benjamin Soria</b><br>
<i>MIT 2.S007 Design and Manufacturing I (NEET Autonomous Machines), Spring 2022</i><br>
🏆 Autonomous Complexity Prize (called the "Vision Prize" after the competition's Avengers theme)
<p>The competition didn't require autonomy, but I built a fully autonomous robot anyway: PID line following on dual light sensors, wheel-encoder and IMU odometry, and a 3D-printed rack-and-pinion gripper that stops closing when its force sensors detect a firm grasp.</p>
</td>
</tr>
</table>

**Other work:** an [aquatic test bed](https://github.com/Benjamin-So/turtle-experiment) for benchmarking control on a robotic sea turtle (MIT Distributed Robotics Lab, 2023–24) · multi-stop routing for a package-delivery mobile robot (Lockheed Martin, 2022) · a MATLAB optimization of squat biomechanics (MIT 2.086, 2022).

## News

- **[Mar '25]** Awarded the Jack Kent Cooke Graduate Scholarship (up to $150,000 for graduate study).
- **[Feb '25]** Graduated from MIT with an S.B. in EECS.
- **[Feb '25]** Tangible accepted to the Y Combinator Spring 2025 batch (declined).
- **[Jan '25]** Tangible selected for Founders, Inc. Cold Start: 1 of 4 teams funded from hundreds of applicants.
- **[Dec '24]** Co-founded Tangible Robots.
- **[Sep '24]** Hispanic Scholarship Fund STEM Summit Scholar.
- **[May '24]** Inducted into MIT Eta Kappa Nu (HKN), the EECS honor society.
- **[May '22]** Won the Autonomous Complexity Prize in MIT 2.S007.
- **[May '20]** Named a Gates Scholar, Jack Kent Cooke College Scholar and QuestBridge College Match Scholar.

## Teaching and outreach

- Technical mentor, Tangible Robots, 2025 – present
- Teen counselor, Camp Kesem MIT, 2022 – 2024
- Assistant instructor, MIT Global Teaching Labs: Robotics and 3D Design. Barcelona, January 2023
- Engineering design TA, MITES Saturdays. Cambridge, MA, fall 2022
- Project mentor, Women's Technology Program. Cambridge, MA, summer 2022
- Online facilitator, MITES Semester, summer – fall 2021

## Selected coursework

| Area | Courses |
|---|---|
| Robotics and autonomy | 6.4200 Robotics: Science and Systems · 6.4130 Principles of Autonomy and Decision Making (U/G) · 16.84 Advanced Autonomous Robotic Systems · 6.8301 Advances in Computer Vision (U/G) |
| Machine learning and inference | 6.7810 Algorithms for Inference (G) · 6.036 Introduction to Machine Learning |
| Math | 18.06 Linear Algebra · 18.600 Probability and Random Variables · 6.1200 Mathematics for Computer Science · 18.03 Differential Equations |
| Computer science | 6.1210 Introduction to Algorithms · 6.1020 Software Construction |
| Control and dynamics | 2.14 Analysis and Design of Feedback Control Systems (U/G) · 2.004 Dynamics and Control II · 6.2000 Electrical Circuits: Modeling and Design of Physical Systems |

(G) graduate subject · (U/G) undergraduate listing of a subject taught jointly with its graduate version

# What was found: Instant adaptation

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
The technical failure is well shown in papers: near-zero success after a friction or balance change (https://arxiv.org/abs/2611.13592), and current world models struggling with robots they have not seen (https://arxiv.org/abs/2608.05799). A 2026 review says per-site training is slow and costly for paid robot deployments (https://roboticlearning.substack.com/p/twirl-24-post-training-in-robotics). No buyer asking for this specifically for a world model was found.

## Who might pay
In principle, robot companies running one model across many arms, grippers and payloads. In practice they would probably expect it inside the robot model they already buy.

## What the second check changed
The status moves from company_does_it to company_next_door. Dream-1 does not fit itself to a robot: it outputs gripper positions, relies on the customer's own software to turn them into joint movements, and its post warns about robots whose movement differs sharply from what it has seen. When that falls short, Dream Labs runs a tuning job, which is a training run. Stanhope's product learns places and mission state, not how one machine moves. The clearest seller of the same benefit is Skild, whose models adjust from recent experience or one video with fixed weights and are not presented as world models. The papers are stronger than the first answer showed: LeMémoire is the idea itself in JEPA form, and a December 2026 paper estimates payload while a humanoid runs. Promise stays at 2. The pain is real, since Skild says new data and another training round for every change does not scale, but large robot-model firms are absorbing it. The simple route is also strong: NVIDIA reports 95% success on 50 new tasks after five demonstrations each, under 3 minutes of robot data, and 30 minutes of tuning on one RTX 5090. That test covers new tasks, not hidden friction or wear.

## Closest matches
- [LeMémoire: Memory-Conditioned JEPA World Models](https://arxiv.org/abs/2611.38780) (paper, same): A JEPA world model that adapts to hidden friction or motor changes by storing its own past moves and results, with no weight changes, raising success on out-of-range conditions in one test from 50% to 72%.
- [WMsysID: World-Model-Based System Identification and Adaptive Humanoid Control](https://arxiv.org/abs/2612.25700) (paper, same): Uses a world model to work out a robot's physical settings from its own movements, within seconds in simulation, flags unreliable estimates, and estimates payload on a real humanoid while it runs.
- [Skild AI S1](https://www.skild.ai/blogs/s1) (company, near): A robot control model that performs an unseen task after being shown one video, with no change to its weights; it adapts to new tasks, not to a machine's friction or wear.
- [Skild AI, revenue and deployment post](https://www.skild.ai/blogs/skild-crosses-100m-arr) (company, near): Claims over 60 paying customers and says that collecting new data and retraining after every change on a site is not scalable, which is why it built S1.
- [NVIDIA GR00T 2](https://research.nvidia.com/labs/gear/gr00t-2/) (other, near): A model that predicts video and robot actions together and reaches 95% on 50 tasks new to that robot after five demonstrations per task and a 30-minute tuning run on one RTX 5090.
- [kausable](https://tech.eu/2026/07/23/kausable-raises-eur12m-to-rethink-how-ai-learns/) (company, loose): Raised €12M for what it calls causal world models that adapt to a new situation from a handful of examples without retraining; robotics is named as a target, but the article excerpt read shows no robot product.
- [Dream Labs (Dream-1)](https://dreamlabs.ai/research/dream-1/) (company, near): An API at $3 an hour that controls new two-armed gripper robots without any recordings from them; when that is not good enough the company runs a tuning job on as little as 5 minutes of data, which is still a training run.
- [Stanhope AI (Petra)](https://www.stanhopeai.com) (company, near): Sells a world model of about 20 million parameters that runs on board drones and robots and, by its own claim, adapts mid-mission without retraining or prior training data; it is shown for navigation and exploration, not for predicting one machine's exact motion.
- [Skild AI (Skild Brain)](https://www.skild.ai/blogs/omni-bodied) (company, near): One robot control model, not presented as a world model, that adjusts within seconds to lost limbs, jammed wheels or added load by using its recent experience, with no tuning.
- [T2-z: Test-Time Optimization of Environment Latents for Robotic World Models](https://arxiv.org/abs/2610.22364) (paper, same): Keeps the world model frozen and fits only a small hidden setting from as little as one interaction, raising action success from 33.73% to 72.96% across 7 simulated and 4 real robot tasks.
- [Few-Shot Residual Adaptation of Pretrained Latent World Models](https://arxiv.org/abs/2611.13592) (paper, same): After a shift in balance point or friction cut a frozen world model's success to near zero, small corrections learned from three episodes brought a real robot back to 90% and 100%.
- [Toward Hardware-Agnostic Quadrupedal World Models](https://arxiv.org/abs/2604.08780) (paper, same): Feeds a written description of a four-legged robot's body into one world model so it works on unseen four-legged robots with no tuning or warm-up, which is the spec-sheet version of this idea within one robot family.

## Turned out not to match
- Dream Labs Dream-1: works on unseen two-armed gripper robots by generalising, not by fitting itself to one; its data-based route is a tuning run.
- Stanhope AI Petra: adapts to surroundings and mission changes during a flight; nothing on its page says it learns a machine's own weight, friction or wear.
- Few-Shot Residual Adaptation (arXiv 2611.13592): a real close match, but it does train small correction parts on three episodes, so it is not strictly free of training.
- The quadruped paper (arXiv 2604.08780) holds as a same match for the spec-sheet version, but it is now titled Morphology-Conditioned World Model for Cross-Embodiment Quadrupedal Locomotion and covers only four-legged robots.

## World model companies whose pages mention it
- [Dream Labs (Dream-1 robot model)](https://dreamlabs.ai/research/dream-1/) (sells it): It runs on many unseen two-armed robots with no data from them, and shows improvement after five minutes of recording, though that second route does use a fine-tuning run and harder hardware needed 77 to 98 minutes.
- [Sereact](https://sereact.ai/posts/cortex-2-0-multi-gripper-generalization) (does it in house): A new gripper is added with a small set of remote-controlled demonstrations and no retraining of the planner, though a small gripper-specific part is still trained and the number of minutes is not given.
- [kausable](https://tech.eu/2026/07/23/kausable-raises-eur12m-to-rethink-how-ai-learns/) (does it in house, partly): The model is trained once and then picks up new tasks from a handful of examples with no weight changes, but this is shown only on time-series forecasting; robots are named as a priority, not demonstrated.
- [RLWRLD](https://www.rlwrld.ai/en/insight/blog/116) (does it in house): Its robot-rendering world model was applied to two robots and several hands it had not been trained on, using only a rendering of each robot's body model and no extra training; these are early example videos, and whether they improve robots is listed as the next test.
- [Stanhope AI](https://www.stanhopeai.com/civilian) (sells it): A new site or task is set up by changing the specification of the mission model, with no new dataset and no retraining.
- [VAST (Tripo AI)](http://vast-eden.ai/data/projects.js) (does it in house): After training on four robots, Mira-Action works out commands for a fifth from that robot's geometry without training a new decoder; this is a research result in simulation.
- [Manifold AI](https://arxiv.org/abs/2607.18840) (does it in house): The robot model can follow a new task from a demonstration video, including one made by a different body, by keeping the video in its context; this is shown for new tasks on a model already tuned for the robot, not for setting up a new robot or site.
- [Rhoda AI](https://www.rhoda.ai/research/direct-video-action) (does it in house): Shown one human demonstration, the robot sorts unseen objects in a new setting with no change to the model; this is shown for simple tasks, not for a new robot body.
- [BASAL Intelligence (本溯智能)](https://www.163.com/dy/article/L8OORBB60556MV0F.html) (announced only): The stated goal is that a robot moved to a new place adapts from a few demonstrations and its own tries with no retraining; this is an action model, with the world model only as supporting research, and the post says on-site results still have to be shown.
- [Galbot (银河通用)](https://arxiv.org/abs/2607.06988) (does it in house): WAM-TTT adapts a frozen world-action model to new tasks and homes from raw human videos with no robot actions or labels, by updating a small added memory instead of task-specific fine-tuning; Galbot's site calls it its latest roll-out technology.
- [Daxiao Robotics (大晓机器人, ACE Robotics)](https://www.acerobotics.com/news/282.html) (does it in house): With one human demonstration video and no change to the model's weights, success on an unseen coffee-pouring task rose from 0% to 70% on a real robot; this is for new tasks, not new robots or sites.

## LLM companies it came from
Nace.AI, Norizon AI (无涯智远), Fish Audio, Flapping Airplanes, Outset, Genera, Aesona, June AI

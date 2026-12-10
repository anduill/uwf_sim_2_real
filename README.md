# From Simulation to Reality

Reference repository for the CAP 6606 survey *From Simulation to Reality: Generalizing Embodied Agents for Physical Interaction*. The bibliography is [`references.bib`](references.bib). The paper source is [`main.tex`](main.tex). Cited PDFs live under [`papers/`](papers/), grouped by the survey taxonomy.

Each folder is named after the section of the paper that uses its references, and the numbered prefixes follow the paper's section order. The Background (Section 2) and Embodied Agent Tasks (Section 4) sections draw on works filed in these folders rather than having folders of their own.

`papers/09-uncited/` is outside the taxonomy. Those PDFs are not cited in the paper.

## Taxonomy

| Folder | Category | Paper section | What belongs here |
| --- | --- | --- | --- |
| `papers/01-from-simulation-to-the-real-world` | From Simulation to the Real World | 3 (and 2, Background) | The sim-to-real gap: vision, dynamics, environment, and onboard compute |
| `papers/02-embodied-metrics-and-evaluation` | Embodied Metrics and Evaluation | 5 | Definitions of the scores |
| `papers/03-benchmarks-and-datasets` | Benchmarks and Datasets | 6 | Tasks and testbeds a policy is scored on |
| `papers/04-simulation-fidelity` | Simulation Fidelity | 7.1 | Make the simulator match the measured world |
| `papers/05-cross-embodiment-training` | Cross-Embodiment Training | 7.2 | Train a policy across bodies |
| `papers/06-hierarchical-policies` | Hierarchical Policies | 7.3 | Separate the decision from low-level actions, and keep the decision efficient |
| `papers/07-scenario-synthesis` | Scenario Synthesis | 7.4 | Build or sample a wider set of scenarios |
| `papers/08-falsification-and-validation` | Falsification and Validation | 7.5 | Find failures and estimate real-world performance |

Each PDF is filed once, under the contribution the survey uses it for.

## From Simulation to the Real World (Section 3)

A policy trained in simulation fails on hardware when appearance, dynamics, the surrounding environment, or the onboard computer differ from the assumptions used in training. This category holds the surveys and problem statements that define those gaps and the tasks an embodied agent is asked to perform.

- `embodiedAiSurvey.pdf` — `embodiedAiSurvey`
- `uavVln.pdf` — `uavVln`
- `droneTestingPipeline.pdf` — `droneTestingPipeline`

## Embodied Metrics and Evaluation (Section 5)

A metric turns a trajectory, an image, or a finished task into a number: whether the agent arrived, how costly the path was, how far the estimated pose drifted, or how close a rendered view is to a real image.

- `lpips.pdf` — `lpips`
- `rgbdSlam.pdf` — `rgbdSlam`
- `ssim.pdf` — `ssim`

## Benchmarks and Datasets (Section 6)

A benchmark fixes the embodiment, the observations, the task, and the rule for success, so different methods can be compared on the same problem. The sets here cover navigation, question answering, manipulation, deformable objects, and multi-agent household work, indoors and outdoors.

- `alfred.pdf` — `alfred`
- `dualCognition.pdf` — `dualCognition`
- `eqa.pdf` — `eqa`
- `habitat.pdf` — `habitat`
- `matterport3d.pdf` — `matterport3d`
- `navEval.pdf` — `navEval`
- `objectNav.pdf` — `objectNav`
- `r2r.pdf` — `r2r`
- `softgym.pdf` — `softgym`
- `spatialUav.pdf` — `spatialUav`
- `travelUav.pdf` — `travelUav`
- `vlnCe.pdf` — `vlnCe`

## Simulation Fidelity (Section 7.1)

These methods pertain to simulator fidelity and how to make it more comparable to the real world in some aspect.

- `gsslam.pdf` — `gsslam`
- `real2sim2real.pdf` — `real2sim2real`
- `visionsim.pdf` — `visionsim`
- `wanderland.pdf` — `wanderland`

## Cross-Embodiment Training (Section 7.2)

One controller is trained across many vehicles, or a skill observed on one body is executed by another. The aim is a policy that carries motor skill to a platform it was not originally trained on.

- `groot.pdf` — `groot`
- `raptor.pdf` — `raptor`

## Hierarchical Policies (Section 7.3)

Long-horizon behavior is split across policies that run at different timescales: one module chooses where to go, what to say, or where to look, and another turns that choice into motor commands. End-to-end models such as AeroVLA are the counterpoint, and the cost of each high-level decision in time, collisions, or communication is part of the design.

- `aerovla.pdf` — `aerovlaPlus` (AeroVLA+)
- `aerovlaEccv.pdf` — `aerovlaEccv`
- `assumptionsToActions.pdf` — `assumptionsToActions`
- `coela.pdf` — `coela`
- `lookAround.pdf` — `lookAround`

## Scenario Synthesis (Section 7.4)

The training and test worlds are generated from a specification, a program, or a language request, rather than taken from static environments. Sampling that distribution is how a policy is exposed to rare layouts.

- `openfly.pdf` — `openfly`
- `scenic.pdf` — `scenic`
- `simworldStudio.pdf` — `simworldStudio`

## Falsification and Validation (Section 7.5)

Falsification searches a scenario distribution for an input that violates a safety constraint. Validation estimates the real-world value of a performance metric.

- `scenicFalsification.pdf` — `scenicFalsification` (VerifAI)
- `sim2val.pdf` — `sim2val`

## Also discussed elsewhere

These PDFs stay in the folder above. The paper also uses them in another role.

- Wanderland is the simulation-fidelity method, the image-goal navigation benchmark, and the reconstruction step in the open challenges.
- TravelUAV and EQA are benchmarks and also the planner-controller examples in Hierarchical Policies.
- CoELA is a hierarchical policy and the Communicative Watch-And-Help benchmark.
- Learning to Look Around is the exploration example in Hierarchical Policies and a perception benchmark.
- Real2Sim2Real is the calibration example in Simulation Fidelity and the data-expansion example in Scenario Synthesis.
- AeroVLA+ also supplies the real-flight metrics and the onboard-deployment example in Section 3.
- SpatialUAV is the spatial-relation benchmark and the source of the direction, distance, heading, and translation scores.

## Uncited

`papers/09-uncited/` holds PDFs that are not cited in `main.tex`: `aerialDialogNav.pdf`, `aerialVln.pdf`, `citygenagent.pdf`, `cosmos.pdf`, `cosmosAlign.pdf`, `latentSafetyFilters.pdf`, `mobileAloha.pdf`, `replica.pdf`, `slamTutorial.pdf`, and `wan.pdf`.

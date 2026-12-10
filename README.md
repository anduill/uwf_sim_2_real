# From Simulation to Reality

Reference repository for the CAP 6606 survey *From Simulation to Reality: Generalizing Embodied Agents for Physical Interaction*. The bibliography is [`references.bib`](references.bib). The paper source is [`main.tex`](main.tex). Cited PDFs live under [`papers/`](papers/), grouped by the survey taxonomy.

The numbered prefixes only fix display order. The taxonomy label is the words after the number. Section headings in `main.tex` have not yet been renamed to these labels.

`papers/09-uncited/` is outside the taxonomy. Those PDFs are not cited in the paper.

## Taxonomy

| Folder | Category | What belongs here |
| --- | --- | --- |
| `papers/01-foundations` | Foundations | The sim-to-real gap: vision, dynamics, environment, and onboard compute |
| `papers/02-benchmarks-and-datasets` | Benchmarks and Datasets | Tasks and testbeds a policy is scored on |
| `papers/03-evaluation-metrics` | Evaluation Metrics | Definitions of the scores |
| `papers/04-scene-fidelity` | Scene Fidelity | Make the simulator match the measured world |
| `papers/05-embodiment-transfer` | Embodiment Transfer | Train a policy across bodies |
| `papers/06-hierarchical-control` | Hierarchical Control | Separate the decision from low-level actions |
| `papers/07-scenario-synthesis` | Scenario Synthesis | Build or sample a wider set of scenarios |
| `papers/08-failure-search-and-validation` | Failure Search and Validation | Find a violating scenarios and failures |

Each PDF is filed once, under the contribution the survey uses it for.

## Foundations

A policy trained in simulation fails on hardware when appearance, dynamics, the surrounding environment, or the onboard computer differ from the assumptions used in training. This category holds the surveys and problem statements that define those gaps and the tasks an embodied agent is asked to perform.

- `embodiedAiSurvey.pdf` — `embodiedAiSurvey`
- `uavVln.pdf` — `uavVln`
- `droneTestingPipeline.pdf` — `droneTestingPipeline`

## Benchmarks and Datasets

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

## Evaluation Metrics

A metric turns a trajectory, an image, or a finished task into a number: whether the agent arrived, how costly the path was, how far the estimated pose drifted, or how close a rendered view is to a real image.

- `lpips.pdf` — `lpips`
- `rgbdSlam.pdf` — `rgbdSlam`
- `ssim.pdf` — `ssim`

## Scene Fidelity

These methods pertain to simulator fidelity and how to make it more comparable to the real world in some aspect.

- `gsslam.pdf` — `gsslam`
- `real2sim2real.pdf` — `real2sim2real`
- `visionsim.pdf` — `visionsim`
- `wanderland.pdf` — `wanderland`

## Embodiment Transfer

 One controller is trained across many vehicles, or a skill observed on one body is executed by another. The aim is a policy that carries motor skill to a platform it was not originally trained on.

- `groot.pdf` — `groot`
- `raptor.pdf` — `raptor`

## Hierarchical Control

Long-horizon behavior is split across policies that run at different timescales: one module chooses where to go, what to say, or where to look, and another turns that choice into motor commands.

- `aerovla.pdf` — `aerovlaPlus` (AeroVLA+)
- `aerovlaEccv.pdf` — `aerovlaEccv`
- `assumptionsToActions.pdf` — `assumptionsToActions`
- `coela.pdf` — `coela`
- `lookAround.pdf` — `lookAround`

## Scenario Synthesis

The training and test worlds are generated from a specification, a program, or a language request, rather than taken from static environments. Sampling that distribution is how a policy is exposed to rare layouts.

- `openfly.pdf` — `openfly`
- `scenic.pdf` — `scenic`
- `simworldStudio.pdf` — `simworldStudio`

## Failure Search and Validation

Falsification searches a scenario distribution for an input that violates a safety constraint. Validation estimates the real-world value of a performance metric.

- `scenicFalsification.pdf` — `scenicFalsification` (VerifAI)
- `sim2val.pdf` — `sim2val`

## Also discussed elsewhere

These PDFs stay in the folder above. The draft also uses them in another role.

- Wanderland is the scene-fidelity method and the image-goal navigation benchmark.
- CoELA is the hierarchical controller and the Communicative Watch-And-Help benchmark.
- Learning to Look Around is the planner-controller split and a perception benchmark.
- SpatialUAV is the spatial-relation benchmark and the source of the direction, distance, heading, and translation scores.

## Uncited

`papers/09-uncited/` holds PDFs that are not cited in `main.tex`: `aerialDialogNav.pdf`, `aerialVln.pdf`, `citygenagent.pdf`, `cosmos.pdf`, `cosmosAlign.pdf`, `latentSafetyFilters.pdf`, `mobileAloha.pdf`, `replica.pdf`, `slamTutorial.pdf`, and `wan.pdf`.

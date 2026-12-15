# Artificial Systems: Internal Dynamics

An independent computational research project investigating how a minimal artificial system receives external stimuli, processes input, develops an internal state, and retains or loses that state when its environmental input changes.

## Central research question

**How do artificial systems process external stimuli, develop internal states, and retain or lose those states when their environmental inputs change?**

## About this project

This project began as a personal experimental exploration. The Auctor wanted to construct a minimal computational system, expose it to a controlled external stimulus, observe changes in its internal variables, withdraw the stimulus, and examine what remained.

The purpose is to learn through direct computational experimentation and to make the resulting experiments accessible for others to inspect, reproduce, question, and extend. The project does not claim that the mechanisms explored here are unprecedented.

## Current contents

The repository currently contains one notebook:

- [`Experiment_001_A001.ipynb`](Experiment_001_A001.ipynb) — the initial experiment.

### Experiment 001: stimulus processing and internal-state persistence

The notebook develops the experiment in stages:

1. **Environment:** creates a 100 × 100 visual field and a circular stimulus.
2. **Input mechanism:** passes the visual field to a minimal agent and calculates its mean intensity.
3. **Threshold processing:** converts the measured activation into a binary internal state using a threshold.
4. **Persistent internal state:** introduces a leaky integration update:

   \[
   S_t = 0.7S_{t-1} + 0.3I_t
   \]

   where \(S_t\) is the current internal state, \(S_{t-1}\) is the previous internal state, and \(I_t\) is the current input activation.
5. **Recording and visualisation:** runs a 30-step sequence, with the stimulus present for 10 steps and absent for 20, records input and state values, and visualises their development.

The notebook's final experiment shows that the internal numerical state does not immediately become zero when the stimulus is withdrawn. Instead, it decays over subsequent steps under the implemented update rule.

## Scope and limitations

This is an elementary computational model. In its current form, it:

- receives a visual field represented as a numerical array;
- calculates mean pixel intensity;
- applies a simple threshold in an initial processing stage;
- updates a scalar internal state using a leaky integration rule;
- records and visualises input and state values over time.

It does **not** establish object recognition, semantic understanding, learning, autobiographical memory, subjective experience, or consciousness. The persistent scalar variable should not be confused with a full cognitive memory system.

The broader interest of the project includes artificial perception, cognition, and the possibility of artificial consciousness. Those are motivations for further investigation, not conclusions established by this first experiment.

## Running the experiment

The notebook requires Python, NumPy, Matplotlib, and IPython/Jupyter.

Install the listed dependencies:

```bash
python -m pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Experiment_001_A001.ipynb` and run its cells in order.

The notebook is preserved as the original experimental record. Future revisions or additional experiments should be identified separately rather than silently replacing the original.

## Development and AI assistance

AI tools were used to generate and refine portions of the project's code and to support the preparation and refinement of documentation. This assistance is acknowledged openly. The Auctor does not claim to have independently written every line of code.

The research question, experimental direction, and overall course of this personal exploration and experimentation are directed by the Auctor. Further details of the Auctor's private ideation process are not part of this disclosure.

## Code provenance and third-party rights

No code was intentionally copied or knowingly reproduced from a Git repository, online distributor, or other third-party codebase in developing this project. The implementation was generated and refined through AI-assisted development in the course of the Auctor's experimentation.

Similarities between this project's code and existing implementations may arise from common programming approaches, independently generated implementations, or patterns reflected in AI-generated output. No claim is made that AI training material is necessarily public domain or that every generated line is wholly unprecedented.

Although reasonable care is taken to respect applicable third-party rights, unintended similarities or potential licensing conflicts cannot be categorically ruled out. Anyone identifying a possible instance of third-party code, an attribution omission, or an applicable licensing concern is welcome to notify the Auctor. Such concerns will be examined and, where validated, appropriately addressed through attribution, replacement, modification, removal, or another suitable corrective action.

## Licence

This project is released under the MIT License. See [`LICENSE`](LICENSE).

The licence applies to material for which the project Auctor has the rights to grant those permissions. Any third-party materials or components, if identified, remain subject to their applicable terms.

## Future development

Further experiments may investigate different stimulus conditions, alternative internal-state dynamics, persistence, decay, and more complex forms of interaction. These are prospective directions; they should not be read as functionality already implemented in this repository.

---

**Auctor**  
Independent experimental project

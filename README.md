# Meta Universal Brain Model for Simple BCI

An independent engineering pilot study evaluating Meta's Universal Brain Model (UBM) on **PiEEG XR**, a low-cost, eight-channel dry-electrode EEG headset for brain–computer interfaces (BCIs) and extended reality (XR).

**Can a pretrained brain foundation model provide a decoding advantage over classical signal-processing methods on affordable EEG hardware?**

## Paper

[**Read the full preprint (PDF)**](./Universal_Brain_Model_PiEEG_XR_Pilot_Study.pdf)

*Does a brain foundation model work on a low-cost 8-channel dry EEG headset? A pilot study with PiEEG XR and Meta's Universal Brain Model*

Ildar Rakhmatulin and Youssef El Abbassi — PiEEG, December 2026.

## Video demonstration

[![Watch the demonstration on YouTube](https://img.youtube.com/vi/r2BcLxH9sOU/hqdefault.jpg)](https://www.youtube.com/watch?v=r2BcLxH9sOU)

[Watch on YouTube](https://www.youtube.com/watch?v=r2BcLxH9sOU)

## Project overview

We integrated the publicly released UBM EEG encoder into Brain Lab, a module of PiEEG Server for EEG recording, experimental cueing, online decoding and benchmarking. The pilot compares frozen foundation-model embeddings against two conventional feature extraction methods using the same logistic regression classifier.

| Component | Configuration |
| --- | --- |
| Headset | PiEEG XR, 8 dry electrodes |
| Electrode coverage | Forehead and temples |
| Acquisition | ADS1299, 24-bit, nominal 250 Hz |
| Transport | Bluetooth Low Energy |
| Foundation model | UBM small EEG encoder, v0.1, frozen |
| Analysis window | 8 seconds; 2-second step for offline evaluation |
| Feature sets | UBM (384), log band power (48), Riemannian tangent space (36) |
| Classifier | L2-regularized logistic regression |
| Evaluation | Leave-one-cycle-out and cross-participant testing |

The pilot involved two participants, one session each, and three tasks:

- Eyes open versus eyes closed
- Rest versus mental arithmetic
- Four facial expressions: neutral, smile, raised eyebrows and jaw clench

## Results

Eyes-open versus eyes-closed classification was the strongest result. The table reports balanced accuracy; the binary chance baseline is 50%.

| Evaluation | Band power | Riemannian | UBM |
| --- | ---: | ---: | ---: |
| Participant 1 | 81% | **92%** | 83% |
| Participant 2 | 75% | **83%** | 72% |
| Pooled | 67% | **81%** | 69% |
| Train P1 → test P2 | 50% | 50% | 50% |
| Train P2 → test P1 | 50% | 58% | 58% |

Both recordings had no detected sample-counter gaps. Riemannian features achieved the highest numerical accuracy in each cross-validated eyes-task evaluation. UBM performed similarly to log band power. Cross-participant transfer, mental arithmetic and facial expression classification were inconclusive in this pilot.

## Engineering takeaways

- A frozen brain foundation model can be integrated with a low-cost wireless EEG acquisition and online decoding pipeline.
- Under the tested configuration, UBM did not provide an observed decoding advantage over conventional features.
- Electrode mapping, dry-electrode contact quality and user-specific calibration are important practical challenges.
- The frontal/temporal montage is sensitive to ocular and muscular activity; the experiment does not independently isolate cortical signal contributions.

These results are exploratory: only two participants and three cycles per task were recorded, one session had substantial signal contamination, and the electrode map used by UBM was uncertain. This is a technical feasibility benchmark, not a general assessment of UBM's capabilities.

## Related projects and resources

- [PiEEG Server — acquisition and Brain Lab software](https://github.com/pieeg-club/PiEEG-server)
- [Meta FAIR — Universal Brain Model](https://github.com/facebookresearch/universal-brain)
- [PiEEG Server preprint](https://doi.org/10.20944/preprints202607.0079.v1)
- [PiEEG XR preprint](https://doi.org/10.20944/preprints202606.0016.v1)

The pilot datasets (raw EEG, events, electrode maps and UBM embeddings) are available from the corresponding author on request, as described in the paper.

## Citation

Citation metadata is also available in [CITATION.cff](./CITATION.cff).

```bibtex
@misc{rakhmatulin2026ubm,
  author = {Rakhmatulin, Ildar and El Abbassi, Youssef},
  title  = {Does a brain foundation model work on a low-cost 8-channel dry EEG headset? A pilot study with PiEEG XR and Meta's Universal Brain Model},
  year   = {2026},
  note   = {Pilot study, preprint},
  url    = {https://github.com/pieeg-club/meta-universal-brain-simple-bci}
}
```

## Licensing and contact

This repository is licensed under the [MIT License](./LICENSE).

Meta's UBM source code is MIT-licensed; its released model weights are distributed under CC BY-NC 4.0. Refer to the upstream project for applicable terms. The authors are affiliated with PiEEG, the developer of the headset evaluated in this study. This is an independent evaluation, not an official Meta project.

Correspondence: [ildar@pieeg.com](mailto:ildar@pieeg.com)

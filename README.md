
# Adaptive Multi-Objective TinyML Compression Framework

## Project Overview

This research project investigates model compression and optimization
for resource-constrained edge intelligence using knowledge distillation,
magnitude pruning, TFLite quantization, Pareto analysis and
reinforcement-learning-based configuration selection.

The experiments use a 10-class waste classification dataset.

## Research Workflow

1. Baseline architecture evaluation:
   - ResNet50
   - MobileNetV2
   - NASNetMobile

2. Teacher model:
   - ResNet50

3. Knowledge distillation student architectures:
   - Custom DSCNN
   - MobileNetV3-Small
   - SqueezeNet 1.1

4. Selected student:
   - MobileNetV3-Small

5. Global magnitude pruning:
   - 0%
   - 10%
   - 20%
   - 30%

6. TFLite quantization:
   - FP32
   - FP16
   - INT8

7. Multi-objective analysis:
   - Accuracy
   - Macro-F1
   - Model size
   - Inference latency

8. Final evaluation:
   - Test classification metrics
   - Robustness testing
   - Tensor memory proxies
   - Process memory profiling

## Selected Configuration

Pruning: 20%

Quantization: FP16

Selected configuration: prune_20_FP16

## Final Test Results

Accuracy: 87.28%

Macro-F1: 86.61%

Model size: approximately 1.8239 MB

Mean latency and other resource measurements are available in:
results/TinyML_Final_Resource_Profile.csv

## Important Experimental Notes

- Latency was measured in the Kaggle CPU environment.
- Tensor-size values are proxies, not peak inference RAM.
- Process RSS is host-process memory, not device-specific RAM.
- No physical-device energy measurement is claimed.
- Test data should be reserved for final evaluation, not model selection.
- Unstructured pruning sparsity does not automatically imply a smaller
  dense TFLite file or faster inference.

## Reinforcement Learning Artifact

Check the rl_agent folder for exported agent files.

Only describe the selection method as PPO if a genuine PPO policy
and its training implementation/checkpoint are included and verified.
A Q-table or reward-based configuration selector is not a PPO agent.

## Folder Structure

- models/: trained and compressed model files
- results/: CSV reports and experiment results
- visualizations/: generated plots
- rl_agent/: available selection-policy artifacts


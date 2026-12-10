# Deepfake Detection: Image & Video Analyzer

An educational computer vision project for exploring how AI-generated or manipulated faces can be detected in images and short videos. The planned application will extract faces, classify them with a pretrained deepfake detector, and present confidence scores for review.

> **Project status:** This repository is currently a learning plan and project roadmap. It does not yet contain an executable application, model weights, dependency file, or evaluation results. The usage and pipeline described below are the intended direction, not a claim that these features are already implemented.

## Goals

- Build an end-to-end face extraction and classification workflow.
- Start with image analysis, then extend the workflow to short videos.
- Learn practical image and video processing with OpenCV and face detection tools such as MediaPipe or MTCNN.
- Use an existing pretrained deepfake classifier from Hugging Face and/or PyTorch rather than training a large model from scratch.
- Evaluate model behavior, including false positives, using a small public benchmark subset.
- Present the results in an interactive Streamlit or Gradio demo.

## Planned workflow

1. Accept an image or short video from the user.
2. For video, sample frames at a chosen interval.
3. Detect and crop faces from images or sampled frames.
4. Run a pretrained classifier on the face crops.
5. Aggregate per-frame predictions for a video and show confidence scores.
6. Explain that results are model estimates and can be wrong.

The exact model, preprocessing, frame-sampling strategy, aggregation method, supported formats, and score thresholds have not yet been selected or documented.

## Roadmap

| Phase | Focus | Milestone |
|---|---|---|
| 1. Foundations | Python, OpenCV, PyTorch / Hugging Face, image tensors and model basics | Extract frames from a sample video and detect/crop faces |
| 2. Image MVP | Run a pretrained image/face classifier and build a small Streamlit interface | Upload an image and display a real/manipulated prediction with confidence |
| 3. Video and evaluation | Sample video frames, classify detected faces, compare models, and test a small public dataset subset | Video analysis demo and documented evaluation, including a confusion matrix |
| 4. Polish and demo | Improve the interface and documentation; explore deployment to Streamlit Cloud or Hugging Face Spaces | Deployable demo and a short walkthrough |

## Getting started

The application is not implemented in the repository yet, so there are no working install or run commands at this stage. When the code and dependency manifest are added, the planned setup is expected to look similar to:

```bash
git clone https://github.com/priyanshi-717/Deepfake-Detector-TL.git
cd Deepfake-Detector-TL
# Install instructions will be added with the application and requirements file.
# Run instructions will be added once the app entry point is in place.
```

Python basics are helpful. The roadmap introduces the computer vision and machine learning concepts as the project progresses. Google Colab with a free GPU is one suggested option for experimentation; GPU availability is not yet a confirmed application requirement.

## Intended tools

The roadmap proposes the following tools and alternatives. Final choices may change during implementation.

- Python
- OpenCV for image and video handling
- PyTorch and/or Hugging Face Transformers for inference
- MediaPipe or MTCNN for face detection
- Streamlit or Gradio for the interactive demo
- Google Colab as an optional development environment

## Evaluation and limitations

A deepfake classifier can make mistakes. Its predictions should be treated as an initial screening signal, not proof that media is authentic or manipulated. Performance can vary with datasets, generators, codecs, compression, lighting, and face quality.

No model, training data, benchmark scores, or validation results have been published for this project yet. Before relying on predictions, the implementation should document its model source and version, test data, evaluation method, and known failure cases. Avoid using the demo as the sole basis for consequential decisions.


## Project links

- [GitHub repository](https://github.com/priyanshi-717/Deepfake-Detector-TL)
- [Project proposal and roadmap](https://app.notion.com/p/Deepfake-Detection-Image-Video-Analyzer-42dda98d76cf81a9b9efd7f504bb5d3b?source=copy_link)



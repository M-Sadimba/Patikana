# Patikana

**Patikana** is Swahili for "to be found". It is a computer vision prototype that detects desktops, keyboards and mice, built to help schools keep track of the equipment in their computer laboratories.

## Why I built it

A desktop was stolen from our computer laboratory at school and was never found again. There were security guards at the two common gates, yet the device left the premises without a trace. I wanted to know whether a camera could notice what people had missed.

Riara University served as the pilot site for this idea.

## What it does

Given an image or a video, the model draws a box around each item it recognizes and labels it as one of three classes:

- `desktop`
- `keyboard`
- `mouse`

The long-term idea is to connect the model to a sensor or camera at an exit, so that an alarm is raised when equipment leaves the room. **That part has not been built.** This repository covers detection only.

## Dataset

I annotated the images in Roboflow.

| Split | Original images | Images used |
|---|---|---|
| Train | 193 | 579 (three augmented versions of each) |
| Validation | 149 | 149 |
| Test | 50 | 50 |
| **Total** | **392** | **778** |

No original image appears in more than one split.

## Training

| Setting | Value |
|---|---|
| Model | YOLOv5s |
| Starting weights | None (trained from scratch) |
| Image size | 416 |
| Batch size | 16 |
| Epochs | 100 |
| Hardware | Tesla T4 GPU on Google Colab |
| Date | 30 March 2021 |

## Results

### Validation scores

These are the scores of the best saved model, measured on the 149 validation images (301 labelled items):

| Measure | Score | Meaning |
|---|---|---|
| Recall | 0.725 | It found about 72% of the labelled items |
| Precision | 0.278 | About 28% of its detections were correct |
| mAP@0.5 | 0.506 | Overall detection score, from 0 to 1 |
| mAP@0.5:0.95 | 0.191 | The same score with stricter box placement |

![Line chart of recall, mAP and precision over 100 training epochs](training-results.png)

In short, the model finds most items but raises many false alarms. Precision and recall were calculated at YOLOv5's low confidence threshold of 0.1, so a higher threshold should give fewer false alarms and more missed items.

### Video test

I ran the trained model on a video of 1,446 frames, with a confidence threshold of 0.5.

| | Frames with a detection | Share of all frames |
|---|---|---|
| Any item | 724 | 50.1% |
| Keyboard | 578 | 40.0% |
| Desktop | 249 | 17.2% |
| Mouse | 79 | 5.5% |

The model took about 20 milliseconds per frame.

**The video figures are not accuracy.** They show how often the model reported an item, not how often it was right. The video was not labelled, so I cannot say how many items were missed or wrongly identified.

## Limitations

- Too many false alarms for real use. In a school, each one would send a guard to check.
- The best model was chosen using the same validation images it was scored on, so the scores may be slightly optimistic. The 50 test images have not been scored.
- Detections flicker: an item can be found in one frame and lost in the next.
- The model recognizes a type of item, not a specific device. It cannot yet tell a school's desktop from a visitor's.
- 193 original training images is a small set, and it may not cover different rooms, lighting or camera angles.

## Next steps

1. Retrain from pretrained weights to reduce false alarms, then score the model on the 50 test images.
2. Add more images of mice, the least detected item in the video.
3. Test on footage of equipment being carried, since that is what a theft would look like.

## Running the notebook

Open `Patikana.ipynb` in Google Colab and replace `YOUR_ROBOFLOW_LINK` with your own dataset link. The notebook uses software versions from 2021, so some may need updating.

## Credits

- [YOLOv5](https://github.com/ultralytics/yolov5) by Ultralytics.
- The training notebook is adapted from an open-source YOLOv5 tutorial that was first used on a public blood cell detection dataset.
- [Roboflow](https://roboflow.com) for annotation and augmentation.

## Author

Mary Anna Sadimba

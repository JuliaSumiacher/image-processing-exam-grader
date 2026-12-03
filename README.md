# image-processing-exam-grader

Classic image processing with Python and OpenCV: an automatic grader for scanned multiple-choice exams, plus a local histogram equalization tool that reveals details hidden in low-contrast regions of an image.

## Contents

| Path | Description |
| --- | --- |
| `multiple_choice_exam_grader.py` | Detects the answer grid and header fields of a scanned exam, recognizes the marked letter for each question and grades it against an answer key. |
| `local_histogram_equalization.py` | Sliding-window local histogram equalization, comparison of window sizes and noise removal with median and contraharmonic mean filters. |
| `input_images/` | Sample inputs: five scanned exams (`exam_1.png` … `exam_5.png`) and an image with hidden details (`hidden_details.tif`). |
| `output_images/` | Results produced by the scripts. |
| `docs/image-processing-report.pdf` | Full write-up of both problems: methodology, intermediate results and conclusions (in Spanish). |

## Multiple-choice exam grader

Each exam has 10 questions with four options (A, B, C, D) and a header with three fields: **Name**, **Date** and **Class**. The answer key is:

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|----|
| C | B | A | D | B | B | A | B | D | D  |

A question with no answer or with more than one letter marked counts as incorrect.

How it works:

1. **Grid detection** – the image is thresholded and row/column pixel sums are used to locate the table lines and crop each question cell.
2. **Answer extraction** – inside each cell, the answer underline is located and the handwritten letter above it is cropped.
3. **Letter recognition** – connected components detect empty or multiple answers; the number of contours (and contour length) tells apart A, B, C and D.
4. **Header validation** –
   - *Name*: at least two words and no more than 25 characters.
   - *Date*: exactly 8 characters with no spaces.
   - *Class*: exactly one character.
5. **Report** – every exam is graded (a student passes with 6 or more correct answers) and a summary image is generated with each student's name, marking those who passed with an "A".

![Exam results](output_images/exam_results.png)

## Local histogram equalization

Global histogram equalization uses every pixel in the image, so details whose intensity is very close to their local background stay invisible. Local equalization computes the histogram inside a window centered on each pixel and uses it to remap only that pixel, revealing the hidden content in each region.

The script:

- Applies local equalization with 15×15, 30×30 and 45×45 windows and plots each result with its histogram.
- Picks the 30×30 window as the best trade-off between detail and noise.
- Removes the pepper noise introduced by the equalization with a median filter and a contraharmonic mean filter, and compares both. The median filter gives the cleanest result.

| Global equalization | Local equalization (30×30) |
| --- | --- |
| ![Global equalization](output_images/global_equalization.png) | ![Local equalization 30x30](output_images/local_equalization_window_30.png) |

![Window size comparison](output_images/local_equalization_window_comparison.png)

## Getting started

### Requirements

- Python 3.8+
- NumPy, Matplotlib and OpenCV

### Installation

```bash
git clone https://github.com/<your-username>/image-processing-exam-grader.git
cd image-processing-exam-grader

python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

### Usage

Run either script from any directory; paths are resolved relative to the repository:

```bash
python multiple_choice_exam_grader.py
python local_histogram_equalization.py
```

The grader prints the per-question and header results for every exam and saves `output_images/exam_results.png`. The equalization script displays the comparison figures and saves `output_images/local_equalization_window_30_denoised.png`.

> Note: the local equalization is implemented with a pure Python sliding window, so it can take a few seconds per window size.

## Contributing

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-feature`.
3. Commit your changes: `git commit -m "Add my feature"`.
4. Push the branch: `git push origin feature/my-feature`.
5. Open a pull request.

## Authors

- Nancy Lucía Cima
- Gonzalo Longo
- Julia Sumiacher

## License

This project is licensed under the MIT License.

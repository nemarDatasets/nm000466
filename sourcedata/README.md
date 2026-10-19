Handwriting Imagery EEG Dataset

1. Dataset Overview
This dataset contains electroencephalogram (EEG) recordings from participants performing handwriting imagery tasks, including two sub-tasks:

CCS: Chinese character strokes imagery (imagining the strokes of writing Chinese characters).
SV: Single vowels imagery (imagining the strokes of writing single Chinese vowels, e.g., ɑ, o, e).

The dataset adheres to the Brain Imaging Data Structure (BIDS) standard, ensuring interoperability and reproducibility.

2. Directory Structure
The dataset root directory is organized as follows:

.  
├── code/                  # Scripts for data processing (see `code/README.md` for details)  
├── stimuli/               # Stimulus materials (metadata for experimental triggers)  
├── sub-01/...sub-20/      # Subject-level data (note: sub-02, sub-04 are absent; see `participants.tsv`)  
│   └── ses-01/            # Single session (session-1)  
│       └── eeg/           # EEG data and events  
│           ├── sub-<id>_ses-01_task-CCSHI_EEG.bdf  # Raw EEG data (.bdf) for CCS task  
│           ├── sub-<id>_ses-01_task-SVHI_EEG.bdf   # Raw EEG data (.bdf) for SV task  
│           └── sub-<id>_ses-01_task-<task>_events.tsv   # BIDS-compliant event metadata  
├── CHANGES                # Version change log (e.g., bug fixes, data updates)  
├── dataset_description.json # Mandatory BIDS metadata (summary, authors, license, etc.)  
├── LICENSE                # Data usage license (see details below)  
├── participants.json      # Subject metadata (JSON format)  
├── participants.tsv       # Subject metadata (tabular format: age, gender, group, etc.)  
├── task-CCSHI_events.json # Event definitions for CCS task (e.g., `value=1` = "stroke imagery")  
├── task-handwritingimagery_channels.tsv # EEG channel metadata  
├── task-handwritingimagery_coordsystem.json # Coordinate system info  
├── task-handwritingimagery_eeg.json # EEG recording metadata (sampling rate, etc.)  
├── task-handwritingimagery_electrodes.tsv # Electrode positions  
├── task-SVHI_events.json  # Event definitions for SV task (e.g., `value=1` = "vowel stroke imagery")  
└── README.md              # This file: dataset overview and usage guide  

3.1 Prerequisites
To process the data, install the following dependencies (see code/README.md for details):
Python 3.8+
Libraries: mne==1.7.0, pandas>=2.2.2, numpy>=1.26.4, torch>=2.0.0

3.2 Data Conversion (BIDS → Model-Ready Format)
The code/Covert_Event.py script converts BIDS-native events.tsv files into a fixed-width AXXX_Event.txt format required for model training:
1. Navigate to the code/ directory:
2. Update the BIDS root path in Covert_Event.py:
3. Run the script:
Output:
For CCS task: Converted files are saved to code/Hand_Writing_Imagery_CCS_Data/Event_&_ID/.
For SV task: Converted files are saved to code/Hand_Writing_Imagery_SV_Data/Event_&_ID/.

3.3 Model Training with EEGNet
Use the Jupyter notebooks in code/ to train/test the EEGNet model:
﻿
1. Open CCSHI_EEGNet.ipynb (for CCS task) or SVHI_EEGNet.ipynb (for SV task).
2. Update file paths to point to your converted data:
3. Run all cells to execute training/testing.

4. Data Access and Citation
4.1 License
This dataset is released under the Creative Commons Zero (CC0) 1.0 Universal Public Domain Dedication.

Under this license:

You may use, modify, and distribute the data without restrictions (no permission required).
The data is dedicated to the public domain, waiving all copyright and related rights worldwide.

To view the full legal text, visit: https://creativecommons.org/publicdomain/zero/1.0/.

THE DATA IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE, ARISING FROM, OUT OF, OR IN CONNECTION WITH THE DATA OR THE USE OR OTHER DEALINGS IN THE DATA.

4.2 Citation
This dataset is currently submitted to the Data Scientific journal for peer review.
﻿
If you use this dataset in your work, please cite it as follows:
Wang, F. et al. (2025). Handwriting Imagery EEG Dataset (v2.2). Submitted to Data Scientific. Retrieved from [Dataset Repository URL].  
Once published (update with the final DOI after acceptance):
Wang, F. et al. (2025). Handwriting Imagery EEG Dataset (v2.2). Data Scientific, [Volume]([Issue]), [Pages]. https://doi.org/[XX.XXX/datasci.XXXX]  
Note: The DOI and journal details will be updated upon acceptance in Data Scientific. For the latest citation information, refer to the dataset repository or the published article.

5. Known Anomalies
During data validation, we identified label count discrepancies in specific subject-task-session combinations. These anomalies are isolated and do not affect other subjects or sessions.

5.1 Anomaly Details
Specifically, two instances of reduced valid label counts were identified:
1. For sub-06 in the Single Vowels Imagery (SV-HI) task, Session ses-02 contains 225 valid labels (the standard expected count for an SV-HI session is 240).
2. For sub-13 in the Chinese Character Strokes Imagery (CCS-HI) task, Session ses-02 contains 162 valid labels (the standard expected count for a CCS-HI session is 200).

5.2 These discrepancies may arise from: Technical issues: Temporary hardware malfunctions (e.g., trigger misfires, signal dropout) during data collection.
5.3 Recommendations for Data Users
1. Strict analyses (e.g., cross-subject modeling):
Exclude sub-06_ses-02_SVHI and sub-13_ses-02_CCSHI to ensure uniform label counts.
2. Exploratory analyses:
Retain these sessions but explicitly note their particularity in publications or code documentation (e.g., "Analyses include sub-06_ses-02 and sub-13_ses-02 but account for their reduced label counts").

6. Contact
For questions or issues, contact:
Fan Wang
Email: wf17853537709@163.com


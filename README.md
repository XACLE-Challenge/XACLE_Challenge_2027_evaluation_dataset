# XACLE Challenge 2027 evaluation dataset

## Contents

This dataset consists of the following componets:

- Audio–text pairs

	This dataset includes 4,000 audio–text pairs. Each text is written in English.
	All audio samples was converted to mono 16-bit 16 kHz format.

- 11-point-scale semantic-alignment scores between audio and text (per listener)

	This dataset includes subjective evaluation scores for semantic alignment between audio and text.
	The semantic-alignment score is on a an 11-point scale from 0 ("does not match at all") to 10 ("matched exactly").
	Each audio–text pair is evaluated by four native English speakers for the training and validation sets and by eight native English speakers for the test set.

- Average semantic-alignment scores
	
	This dataset includes average semantic-alignment scores for each audio–text pair.

- Model IDs and names for each synthesized audio sample

    This dataset includes the IDs and names of the model used to synthesize each audio sample.

- Listener IDs

	This dataset includes listener IDs of those who scored the semantic alignment between audio and text.

## Download

Please download from [here](https://y-okamoto.sakura.ne.jp/XACLE_Challenge/2027/dataset/XACLE_Challenge_2027_development_dataset.zip)



## Statistics

|  | Test |
| :--- | ---: |
| Evaluations | 16,000 |
| Audio–text pairs | 4,000 |
| Audio duration [s] | 38,744.6 |
| Listeners | 800 |

## File format

- evaluation.csv: There are 6 columns in the each csv file.
	- wave_file_name: The file name of audio.
	- text: The text's corresponding audio.
	- 11-point-scale semantic-alignment score: The evaluation scores for semantic alignment between audio and text by each listener.
	- listener_id: The listener ID who scored the sematic-alignment scores.
    - model_id: The ID of the model used to synthesize the audio.
    - model_name: The name of the model used to synthesize the audio.

- evaluation_average.csv: There are 5 columns in the each csv file.
	- wave_file_name: The file name of audio.
	- text: The text's corresponding audio.
	- average_semantic_alignement_score: The average semantic-alignment scores of each audio-text pair.
    - model_id: The ID of the model used to synthesize the audio.
    - model_name: The name of the model used to synthesize the audio.

## Directory structure

The directory structure of this dataset is as follows:

```
XACLE2027_evaluation_dataset
├── meta_data
│   ├── evaluation.csv
│.  ├── evaluation_average.csv
│   
└── wav
    └── evaluation
        ├── 13500.wav
        ├── 13501.wav
        ├── 13502.wav
        ├──   .
        ├──   .
        └──   .
    
```

<!--
## Citation

```
@INPROCEEDINGS{XACLE2026,
  author={Okamoto, Yuki and Takizawa, Riki and Kishi, Minoru and Kanamori, Yusuke and Tonami, Noriyuki and Nagase, Ryotaro and Takamichi, Shinnosuke and Imoto, Keisuke},
  booktitle={Proc. IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)}, 
  title={XACLE Challenge 2026: The First X-to-Audio Alignment Challenge}, 
  year={2026},
  pages={21877-21879},
}
```
-->

## Acknowledgment

The work was supported by JSPS KAKENHI Grant Number 24K23880, 25K21221, JST Moonshot Grant Number JPMJMS2237.


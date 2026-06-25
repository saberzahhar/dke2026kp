# **SEARCHKeys**

This repository contains the data and methods used in

> Saber Zahhar, Nédra Mellouli, Christophe Rodrigues, Nicolas Travers. *Multi-Domain Keyphrase Prediction via Retrieval-Augmented Ranking: A Resource-Efficient Alternative to Seq2Seq Generation.* DKE 2026.

All source documents and model inferences are [available here.](https://drive.google.com/drive/folders/1KV470zk-vtgy9klkokZ_2I3pHsb-lTT7)

Models fine-tuned for the experiment are [availabled here.](https://huggingface.co/sabsab129/models)

You will find two notebooks, `inference.ipynb` gives a sample of how **SearchKeys** and our baseline **BART-KP** were used, `evaluation.ipynb` gives the evaluation protocol described in the paper:

| &nbsp; | `BioBART-KPBioMed` | `BART-KP20k` | `BART-KPTimes` | `GPT-5.4-nano (7s)` | `GPT-5.4-nano (0s)` | `BART-KP` | **SearchKeys** |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **kpbiomed** | | | | | | | |
| &nbsp;&nbsp;&nbsp;&nbsp;*Present* | **0.400** | 0.342 | 0.111 | 0.295 | 0.183 | <u>0.383</u> | 0.314 <span style="color:#CC0000;font-size:.85em">(-6.9&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Reordered* | 0.042 | 0.022 | 0.003 | <u>0.078</u> | 0.030 | 0.023 | **0.105†** <span style="color:#228B22;font-size:.85em">(+8.2&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Mixed* | 0.025 | 0.006 | 0.002 | <u>0.058</u> | 0.004 | 0.005 | **0.088†** <span style="color:#228B22;font-size:.85em">(+8.3&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Unseen* | 0.041 | 0.009 | 0.008 | <u>0.056</u> | 0.004 | 0.011 | **0.139†** <span style="color:#228B22;font-size:.85em">(+12.8&nbsp;pt)</span> |
| **kp20k** | | | | | | | |
| &nbsp;&nbsp;&nbsp;&nbsp;*Present* | 0.313 | <u>0.365</u> | 0.039 | 0.338 | 0.262 | **0.372** | 0.364 <span style="color:#CC0000;font-size:.85em">(-0.8&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Reordered* | 0.049 | <u>0.075</u> | 0.004 | 0.071 | 0.053 | 0.059 | **0.218†** <span style="color:#228B22;font-size:.85em">(+15.9&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Mixed* | 0.008 | <u>0.025</u> | 0.002 | 0.010 | 0.005 | 0.010 | **0.187†** <span style="color:#228B22;font-size:.85em">(+17.7&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Unseen* | 0.008 | 0.045 | 0.005 | 0.008 | 0.006 | <u>0.066</u> | **0.207†** <span style="color:#228B22;font-size:.85em">(+14.1&nbsp;pt)</span> |
| **kptimes** | | | | | | | |
| &nbsp;&nbsp;&nbsp;&nbsp;*Present* | 0.263 | 0.226 | **0.474** | 0.270 | 0.075 | 0.445 | <u>0.462</u> <span style="color:#228B22;font-size:.85em">(+1.7&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Reordered* | 0.016 | 0.011 | <u>0.453</u> | 0.049 | 0.006 | 0.365 | **0.512†** <span style="color:#228B22;font-size:.85em">(+14.7&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Mixed* | 0.006 | 0.005 | <u>0.402</u> | 0.041 | 0.002 | 0.328 | **0.477†** <span style="color:#228B22;font-size:.85em">(+14.9&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Unseen* | 0.041 | 0.025 | <u>0.260</u> | 0.026 | 0.001 | 0.203 | **0.327†** <span style="color:#228B22;font-size:.85em">(+12.4&nbsp;pt)</span> |
| **total** | | | | | | | |
| &nbsp;&nbsp;&nbsp;&nbsp;*Present* | 0.325 | 0.311 | 0.208 | 0.301 | 0.173 | **0.400** | <u>0.380</u> <span style="color:#CC0000;font-size:.85em">(-2.0&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Reordered* | 0.036 | 0.036 | <u>0.153</u> | 0.066 | 0.030 | 0.149 | **0.278†** <span style="color:#228B22;font-size:.85em">(+12.9&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Mixed* | 0.013 | 0.012 | <u>0.135</u> | 0.036 | 0.004 | 0.114 | **0.251†** <span style="color:#228B22;font-size:.85em">(+13.6&nbsp;pt)</span> |
| &nbsp;&nbsp;&nbsp;&nbsp;*Unseen* | 0.030 | 0.026 | 0.091 | 0.030 | 0.004 | <u>0.093</u> | **0.224†** <span style="color:#228B22;font-size:.85em">(+13.1&nbsp;pt)</span> |

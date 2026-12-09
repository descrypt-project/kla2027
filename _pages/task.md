---
permalink: /task/
title: Task
header:
  overlay_image: /assets/images/header3.png
  overlay_filter: rgba(29, 38, 93, 0.5)
---

## Data

The competition dataset consists of ca. 500 digitised document pages containing historical cipher keys from European archives from ca. 1400 to 1800 CE. It covers a range of layouts, such as:

1. Tabular keys, in which cipher signs and their values are arranged in rows and columns.
2. List-based keys, in which entries appear on separate lines or in aligned groups.
3. Irregular or mixed layouts, in which associations are indicated by proximity, spacing, braces, lines, or other visual cues.

Layout types are not uniformly distributed and the number of elements within each key may range from a few tens to several hundred entries. Furthermore, the material may vary in handwriting, ink and paper condition, image resolution, and symbol complexity.

Ground truth annotations are recorded as polygons, covering the following layout regions: 

- alphabet key: records the correspondence between individual alphabet elements (letters, including occasional double-letters) and code elements. The relationship between these elements is not necessarily one-to-one, and any number of alphabet elements may be mapped to any number of code elements. 
- nomenclature key: analogously to alphabet keys, nomenclature keys contain mappings for nomenclatures, such as entire words and place or personal names.
- key row: a single mapping between plaintext and ciphertext elements, arranged horizontally next to each other. Contained within alphabet and nomenclature keys. 
- key column: same as key row, however plaintext and ciphertext elements are stacked vertically.
- operational element: collections of cipher symbols that do not have a corresponding plaintext element but instead indicate some kind of modification of the final plaintext. Examples are nullifiers, which indicate that the modified element should be removed, and repetition signs, which result in a repetition of the modified elements.
- text: any kind of running text that is not part of a key or an operational element. Text areas may contain a mix of plaintext and ciphertext symbols, for example to demonstrate an encryption.
- other: miscellaneous other layout elements that typically appear in documents, but that are not of immediate relevance to ciphers, and thus this competition. Examples for this are stamps and (digital) watermarks, and figures or drawings.

Note that the distinction into alphabet and nomenclature keys does not give any indication about the layout. Any kind of key may be arranged horizontally, vertically, or in a mixed/free-form style. 


## Task

The competition will evaluate methods for segmenting and classifying various regions of interest in historical cipher key images. Participants will not be required to submit any text recognitions or decipher the meaning of any symbols.

## Evaluation

The evaluation will be carried out at image level. Polygon mean average precision (mAP), summarised over intersection-over-union thresholds from 0.5 to 0.95, with a step size of 0.05, is used as primary metric. Besides this, precision, recall and F1-score (all calculated at IoU=0.5) will be computed. 

Submitted methods are compared both at a class-aggregated level via the macro-average, and with respect to their individual class-level performance. 

A detailed description of the submission format, as well as a sample file, will be provided at the start of the competition.
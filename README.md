# MIN-DETR
DETR Reimplementation that is as minimal as posssible + visualisations.

## Open Questions:
1. Why they compare to RCNN, not Yolos, anchor free methods etc?
2. Understand requirements better
3. Why it's so hard to work with low resolution?
4. Relation with RT Detr
5. Comparison to my favourite detector
https://github.com/facebookresearch/detr/tree/main
## Interesting Files (to me, for my needs)
* datasets/coco_eval.py
* datasets/transforms.py
* datasets/coco.py
* models/position_encoding.py
* models/transformer.py
* models/matcher.py
* models/detr.py
* util/box_ops.py
* models/backbone.py
* util/plot_utils.py
## Uninteresting Files (won't rewrite or include):
* datasets/coco_panoptic.py
* d2/*
* models/segmentation.py
## Files I want to get rid of in minimal version, but that will need some work:
* detr/datasets/\_\_init\_\_.py
* models/\_\_init\_\_.py
* util/misc.py

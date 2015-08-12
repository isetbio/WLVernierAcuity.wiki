The ability to resolve the relative position of two targets (this is to the left of that) is a fundamental visual performance. People make very precise position judgments;  a displacement of less than 1/3rd of the width of a cone can be detected.  For this reason, vernier acuity is sometimes referred to as a hyperacuity. The ability to make this discrimination must depend on a statistical analysis of the spread of light on the cone photoreceptor mosaic.

This repository uses [ISETBIO](https://github.com/isetbio/isetbio) to develop a computational observer for vernier acuity.  The ISETBIO tools include models of the stimulus (scene radiance), the physiological optics, the cone photoreceptor absorptions, eye movements, the cone photocurrent responses, and computational classification methods.  We combine these different tools to model how well a computational observer can judge the relative position of various stimuli under different conditions (luminance levels, spectral power distributions, stimulus duration, eye movement properties, cone mosaic properties, and so forth).

In each of these conditions, we examine how a simple SVM (linear) classifier extracts information from the cone mosaic to classify the vernier targets.

P.S. The definition and discussion of [hyperacuity on wikipedia](https://en.wikipedia.org/wiki/Hyperacuity_(scientific_term)) is misleading or perhaps even wrong.  When this software and wiki page are complete, we should to that page and offer readers this computational explanation.


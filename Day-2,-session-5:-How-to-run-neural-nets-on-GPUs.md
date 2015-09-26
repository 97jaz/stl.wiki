2015-09-26T13:40:XX-05:00 [America/New_York]

- speaker works at Skymind, a startup; they're building a NN platform
- intro to neural nets
- why NNs?
  * useful for image & language processing
    - Siri (NLP)
    - Google Car (computer vision)
    - Netflix (recommendations)
    - finding anomalies
  * why popular now?
    - we finally have enough computational power to make it practical (though training time is still the bottleneck)
    - large volumes of labeled and accessible data available
- GPUs used to make training faster
- NVDIA is leading here, since they've put more effort into writing code to allow their cards to work with NN software
- Issues
  * moving data from main memory => CPU => GPU (latency)
  * branching: avoid it
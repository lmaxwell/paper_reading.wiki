## 
[Learning to Speak Fluently in a Foreign Language: Multilingual Speech Synthesis and Cross-Language Voice Cloning](https://arxiv.org/pdf/1907.04448.pdf)

[demo](http://google.github.io/tacotron/publications/multilingual)

## 摘要

多说话人，多语言TTS based on Tacotron. 
1. using a phoneme input representation to encourage sharing of model capacity across language
2. incoporating a adversarial loss term to encourage the model to disentangle speaker identity( perfectly correlated with language in training data) from speech content
3. futurer scaling up the model by training on multiple speakers of each language, and incoporating an autoencoder input


## 贡献
1. evaluating the effect of using different text input representations in a multilingual TTS model
2. introducing a pre-input token speaker-advesarial loss to enable cross-lingual voice transfer when only one training speaker is available for each language
3. incoporatint an explicit language embedding to the input, which enabling moderate control of speech accent, independent of speaker identity, when the training data contains multiple speakers per language

## 总结

这篇文章是在近期的一系列文章 （tacotron,gst-tacotron, gmm-vae[2] 以及 [3])的基础上，实现多语言，多说话人，以及风格控制的语音合成。


1. **输入编码** 
比较了多语言场景下，grapheme/utf-8/phoneme input , 结论是phoneme input represention 最好

2. **domain advesarial training[3]** 
分离speaker identity(& language) 和 speech content , 使得 text encoder的结果与语言和说话人无关，同时在decoder部分加入language和speaker embedding

3. **VAE[2]**
加入一个vae[2]来表达 latent factors in the training audio, e.g. prosody or background noise

## 主要相关paper:
1. [Disentangling correlated speaker and noise for speech synthesis via data augmentation and adversarial factorization](https://openreview.net/pdf?id=Bkg9ZeBB37)
2. [Hierarchical generative modeling for controllable speech synthesis](https://arxiv.org/pdf/1810.07217)
3. [Domainadversarial training of neural networks](https://arxiv.org/pdf/1505.07818.pdf)
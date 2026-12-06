# Modelli del parlato per K ADR Export

Modelli wav2vec2 CTC compressi (int8, pesi QInt8 solo sulle MatMul) che K ADR Export (dalla 16.77.0) scarica da sola per
«Rifinisci i TC sul parlato», controllandone lo sha256. Sono nelle release di questo repository; ogni zip contiene la cartella del
modello, un LEGGIMI con l'origine e il testo della licenza Apache 2.0.

| Lingua | Modello di origine (Hugging Face) | Licenza |
|---|---|---|
| Italiano | jonatasgrosman/wav2vec2-large-xlsr-53-italian | Apache 2.0 |
| Spagnolo | jonatasgrosman/wav2vec2-large-xlsr-53-spanish | Apache 2.0 |
| Francese | jonatasgrosman/wav2vec2-large-xlsr-53-french | Apache 2.0 |
| Inglese | facebook/wav2vec2-base-960h (conversione ONNX Xenova/wav2vec2-base-960h) | Apache 2.0 |

## Motori della trascrizione (release `motori-trascrizione-1`)

Da K ADR Export e K ADR Room 16.80.0 (Impostazioni ▸ Motore della trascrizione), scaricati a richiesta e controllati con lo sha256.

| Motore | Origine | Licenza |
|---|---|---|
| Parakeet TDT 0.6B v3, int8 | pesi di NVIDIA (nvidia/parakeet-tdt-0.6b-v3), conversione ONNX int8 di sherpa-onnx (sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8), non modificata | CC BY 4.0 (pesi), Apache 2.0 (conversione) |

NVIDIA non sostiene né approva K ADR Export né questo pacchetto.

Contatti: software@ksound.it

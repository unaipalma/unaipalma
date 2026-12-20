<p align="center">
  <img src="./assets/banner.png" alt="" width="100%">
</p>

<p align="center">
  <a href="https://huggingface.co/palmaunai"><img src="https://img.shields.io/badge/HUGGING%20FACE-000000?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face"></a>
  <!-- <a href="https://www.linkedin.com/in/EL-TEU-USUARI"><img src="https://img.shields.io/badge/LINKEDIN-000000?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a> -->
  <a href="https://huggingface.co/palmaunai/fabra-stt-ca-conformer-transducer-large-v1"><img src="https://img.shields.io/badge/PROVA%20FABRA-000000?style=for-the-badge&logo=audiomack&logoColor=4C8DFF" alt="Prova FABRA"></a>
</p>

<details open>
<summary><h3>Hola! Sóc l'Unai 👋</h3></summary>

<table>
<tr>
<td width="62%" valign="top">

**Desenvolupador** · Catalunya

Faig software a mida, webs i automatitzacions. I des de fa un temps, la majoria d'hores se me'n van en una idea: que parlar en català amb una màquina funcioni igual de bé que en anglès.

Per això entreno models de veu. Un que escolta, **FABRA**, i un que parla, **Martí**. Tots dos amb pesos oberts, perquè una llengua no hauria de dependre de l'API d'algú altre.

Si no contesto, probablement estic mirant com baixa una corba de *loss* a les tres de la matinada.

</td>
<td width="38%" align="center" valign="middle">
  <img src="./assets/illustration.png" alt="" width="260">
</td>
</tr>
</table>

</details>

<img src="./assets/divider.png" alt="" width="100%">

### Ara mateix

<!-- Quan fabra-subs sigui públic: enllaça el nom amb https://github.com/unaipalma/fabra-subs i treu «Provant-lo abans d'obrir-lo». -->

| | |
|---|---|
| **FABRA v1** | Publicat a Hugging Face i enviat a l'Arena d'ASR en català del BSC. Esperant veredicte. |
| **fabra-subs** | `fabra-subs video.mp4` i tens subtítols en català (SRT, VTT, TXT o JSON) fets amb FABRA. Provant-lo abans d'obrir-lo. |
| **Martí v5** | La cinquena versió de la veu, entrenant. Les quatre anteriors m'han ensenyat què no s'ha de fer. |
| **Plataforma** | Transcripció en català per a tothom, amb pla gratuït, subscripció i API. En disseny. |

### FABRA

Es diu així per **Pompeu Fabra**. És un Conformer-Transducer de ~120 M de paràmetres, afinat a partir del model d'[AINA](https://huggingface.co/projecte-aina/stt_ca-es_conformer_transducer_large) amb unes 53 hores d'àudio real equilibrat per accents. Els pesos són oberts (CC BY 4.0).

<!-- Quan surti el rànquing de l'Arena del BSC, aquí pot anar la taula de resultats oficials. -->

```python
import nemo.collections.asr as nemo_asr
from huggingface_hub import hf_hub_download

path = hf_hub_download("palmaunai/fabra-stt-ca-conformer-transducer-large-v1",
                       "fabra_stt_ca_conformer_transducer_large_v1.nemo")
model = nemo_asr.models.EncDecRNNTBPEModel.restore_from(path)
print(model.transcribe(["audio_16khz_mono.wav"])[0])
```

### Amb què treballo

<p>
  <img src="https://skillicons.dev/icons?i=py,pytorch,flask,nextjs,react,postgres,mongodb,docker,cloudflare,linux,lua,blender&perline=12" alt="Python, PyTorch, Flask, Next.js, React, PostgreSQL, MongoDB, Docker, Cloudflare, Linux, Lua, Blender">
</p>

I per a la veu: NeMo, Hugging Face i moltes hores de GPU a Kaggle.

### Números

<p>
  <img height="165" src="https://github-readme-stats-eight-theta.vercel.app/api?username=unaipalma&show_icons=true&hide_border=true&bg_color=0d1117&title_color=4C8DFF&icon_color=4C8DFF&text_color=c9d1d9&locale=ca" alt="Estadístiques de GitHub">
  <img height="165" src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=unaipalma&layout=compact&hide_border=true&bg_color=0d1117&title_color=4C8DFF&text_color=c9d1d9&locale=ca" alt="Llenguatges més usats">
</p>

<img src="./assets/divider.png" alt="" width="100%">

<p align="center"><sub>Si proves FABRA i s'equivoca, explica-m'ho. Els errors són el que més m'ajuda a millorar-lo.</sub></p>

<p align="center">
  <a href="https://www.buymeacoffee.com/unaipalma"><img src="https://img.shields.io/badge/BUY%20ME%20A%20COFFEE-000000?style=for-the-badge&logo=buymeacoffee&logoColor=4C8DFF" alt="Buy me a coffee"></a>
  <a href="https://www.paypal.com/donate/?hosted_button_id=E354U6DTDPPLS"><img src="https://img.shields.io/badge/PAYPAL-000000?style=for-the-badge&logo=paypal&logoColor=4C8DFF" alt="PayPal"></a>
</p>

<p align="center">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=unaipalma.profile-readme-2026&left_color=000000&right_color=4C8DFF&left_text=visites" alt="visites">
</p>

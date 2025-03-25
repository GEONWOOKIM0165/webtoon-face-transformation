# Webtoon Face Transformation

**웹툰 주인공 얼굴을 원하는 사람 얼굴로 바꾸고, 말풍선 속 이름까지 갈아 끼우는 파이프라인입니다.**
*Swap a webtoon protagonist's face for someone else's — and rewrite their name in the speech bubbles while you're at it.*

## Introduction

이 파이프라인은 네이버 웹툰 **『국세청 망나니』**의 주인공 **신재현**의 얼굴을 컷에서 잘라내, 사용자가 고른 다른 얼굴(예: 크리스 햄스워스)로 다시 그려 냅니다.

*It pulls Shin Jae-hyun — protagonist of the Naver webtoon 국세청 망나니 — out of the panel and rebuilds his face as someone else's, Chris Hemsworth's for example.*

연세대학교 데이터사이언스학회(DSL) 25-1 모델링 트랙에서 4인 팀으로 진행해 2위를 차지했습니다.

*Built by a team of four for the DSL 25-1 modeling track, where it placed second.*

![pipeline](images/2.png)

## Pipeline Overview

1. **Data Collection & Preprocessing**
   - 웹툰 컷을 수집하고 얼굴 영역을 잘라낸 뒤, 100px 또는 7KB 미만인 크롭은 버립니다.
   - *Collect webtoon panels, crop the face regions, and drop any crop under 100 px or 7 KB — those are too blurry to stylize.*

2. **Face Classification**
   - 1차로 CLIP 임베딩 + 로지스틱 회귀로 후보를 추리고, 최종 주인공 판별은 파인튜닝한 VGG19 분류기가 맡습니다. 1차 필터 스크립트는 크롤링 데이터에 묶여 있어 이 저장소에 포함하지 않았습니다.
   - *A CLIP-embedding + logistic-regression filter narrows the candidates first; a fine-tuned VGG19 makes the final call. That first script is tied to the crawled dataset and is not published here.*

3. **Style Transfer**
   - JoJoGAN으로 실제 인물 얼굴을 웹툰 화풍으로 옮기되, identity loss로 원본 인물의 인상을 유지합니다.
   - *JoJoGAN restyles the real face into the webtoon's art style, with an identity loss keeping the person recognizable.*

4. **Face Swap**
   - JoJoGAN이 만든 웹툰 화풍 이미지에 실제 인물 사진의 얼굴을 Segmind `faceswap-v3` API로 합성합니다. 공개 face swap 체크포인트 대부분이 악용을 막으려 파인튜닝을 차단해 두었기 때문에 호스팅 API를 사용했습니다.
   - *Segmind's hosted `faceswap-v3` API takes the JoJoGAN output as the target and the original photo as the source. We used an API because the open face-swap checkpoints are deliberately locked down against fine-tuning.*

5. **Face Inpainting**
   - 교체 후 남은 경계 이음새를 U-Net 생성자와 PatchGAN 판별자로 다시 그려 메웁니다.
   - *A U-Net generator with a PatchGAN discriminator repaints the seam left behind by the swap.*

   ![inpainting](images/6.png)

   *『국세청 망나니』(그림 스튜디오웨이브 / 원작 동면거북이, 네이버웹툰) 인용. © the original copyright holders.*

6. **OCR-based Name Replacement**
   - 말풍선 속 주인공 이름을 찾아 원하는 이름으로 바꿔 넣습니다.
   - *Find the protagonist's name in the speech bubbles and replace it with one you provide.*

## Important Notes

### ⚠️ 외부 API 키 3종을 직접 발급받아야 합니다

| 단계 | 서비스 | 발급처 | 비용 |
|---|---|---|---|
| 랜드마크 검출 (`dataset/<ep>/label/*.json`) | Face++ Detect | https://www.faceplusplus.com/ | 무료 구간 후 종량제 |
| 이름 치환 (`scripts/utils.py`) | Upstage Document OCR | https://console.upstage.ai/ | 무료 크레딧 후 종량제 |
| 얼굴 교체 (`scripts/faceswap.py`) | Segmind `faceswap-v3` | https://www.segmind.com/ | 호출당 과금 |

무료 구간이 있지만 할당량을 넘기면 바로 과금되니, 에피소드를 여러 편 돌릴 계획이라면 사용량을 확인하세요. 키는 파이프라인 실행 시 인자로 넘깁니다.

*All three have a free tier, but you get billed the moment you go past the quota — keep an eye on it if you run more than a couple of episodes. Pass the keys as arguments when you run the pipeline.*

### ⚠️ 웹툰 크롤링 데이터는 공개하지 않습니다

저작권 문제로 웹툰 이미지 데이터셋, 크롤링 코드, 파이프라인 결과 이미지는 저장소에 포함하지 않았습니다.

*The webtoon dataset, the crawler, and the pipeline's output images are all kept out of this repository for copyright reasons.*

## Model weights

아래 파일은 저장소에 포함되어 있지 않습니다. 실행 전에 내려받아 지정된 위치에 두세요.

*None of these are committed. Download them before running anything.*

| 파일 | 위치 | 받는 곳 |
|---|---|---|
| VGG19 주인공 분류기 | `settings/model_weights.pth` | 직접 학습 (학습 코드는 미공개, 추론만 `scripts/utils.py`) |
| Inpainting 체크포인트 (선택) | `settings/inpainting_checkpoint.pth` | `train_inpainting()`으로 학습 |
| StyleGAN2 FFHQ | `JoJoGAN/models/stylegan2-ffhq-config-f.pt` | 직접 내려받아 배치 ([JoJoGAN](https://github.com/mchong6/JoJoGAN)) |
| e4e FFHQ 인코더 | `JoJoGAN/models/e4e_ffhq_encode.pt` | 직접 내려받아 배치 ([JoJoGAN](https://github.com/mchong6/JoJoGAN)) |
| dlib 68-point 랜드마크 | `JoJoGAN/models/dlibshape_predictor_68_face_landmarks.dat` | `JoJoGAN/util.py`가 자동 다운로드 |
| ArcFace IR-SE50 (identity loss) | `JoJoGAN/pretrained_models/model_ir_se50.pth` | [encoder4editing README](https://github.com/omertov/encoder4editing#pretrained-models) |

## Project Structure

```
webtoon-face-transformation/
├── Demo.ipynb                 # 파이프라인 전체를 여기서 실행합니다 (Colab)
├── README.md
├── requirements.txt
├── scripts/
│   ├── WebtoonCompiler.py     # 데이터 수집 — 저작권 문제로 내용 미공개
│   ├── utils.py               # OCR · 이름 치환 · 얼굴 크롭 · VGG19 분류기
│   ├── faceswap.py            # Segmind faceswap-v3 클라이언트
│   └── Inpainting.py          # U-Net 생성자 + PatchGAN 판별자
├── JoJoGAN/                   # mchong6/JoJoGAN 벤더링 (MIT)
├── settings/
│   ├── FONTS/Freesentation/   # 이름 치환에 쓰는 폰트
│   └── model_weights.pth      # ← 직접 준비 ("Model weights" 참고)
├── images/                    # 파이프라인 다이어그램(자체 제작)과 인용 이미지 1장
├── Report/                    # 기술 보고서 · 발표 자료
├── dataset/                   # ← 직접 준비: dataset/<episode>/{img,label}/
├── real_faces/                # ← 직접 준비: chris.jpg, tony.png ... (하위 폴더 없이)
└── results/                   # ← 실행 시 생성: results/<episode>/{cropped_faces,
                               #    ocr_results, style_transferred_images,
                               #    face_swapped_images, final_result, ...}
```

## Requirements

Python 3.8 이상과 **CUDA GPU가 필요합니다** — `JoJoGAN/jojogan_.py`가 `device='cuda'`를 전제로 동작합니다. PyTorch와 torchvision을 [공식 안내](https://pytorch.org/get-started/locally/)에 따라 CUDA 버전에 맞게 먼저 설치한 뒤 나머지를 설치하세요.

*You need Python 3.8+ and a CUDA GPU. Install PyTorch and torchvision for your CUDA version first, then the rest.*

```bash
pip install -r requirements.txt
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/GEONWOOKIM0165/webtoon-face-transformation.git
cd webtoon-face-transformation
```

### 2. Quick Start

**Demo.ipynb**를 Colab에서 열고 위에서부터 순서대로 실행하세요. 노트북이 `/content/drive/MyDrive/project`를 작업 경로로 가정하므로 저장소를 그 위치에 두거나 셀의 `%cd` 경로를 바꿔야 합니다. 시작 전에 Upstage·Segmind 키를 해당 단계 셀에 넣고, `real_faces/`에 참조할 얼굴 사진을 최소 한 장 넣어 두세요. Face++ 키는 `dataset/<episode>/label/`의 랜드마크 JSON을 만들 때 노트북 밖에서 사용합니다.

*Open **Demo.ipynb** in Colab and run the cells top to bottom. Put your Upstage and Segmind keys in the matching stage cells and drop at least one reference photo into `real_faces/`; the Face++ key is used outside the notebook, when you build the landmark JSON under `dataset/<episode>/label/`.*

## Results

**주인공 얼굴 분류** (VGG19, 검증셋 168장):

| 클래스 | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| 그 외 인물 (0) | 1.00 | 0.99 | 1.00 | 110 |
| 신재현 (1) | 0.98 | 1.00 | 0.99 | 58 |
| **accuracy** | | | **0.99** | **168** |

나머지 단계는 정량 지표 없이 눈으로만 확인했습니다.

*The remaining stages were checked by eye; we did not run FID, identity similarity, or a user study.*

- **Style transfer** — α = 0.5, 1,000 iteration에서 대상 인물의 인상이 유지됩니다. iteration을 500 아래로 내리면 웹툰 화풍이 이겨서 원본 인물을 알아보기 어려워집니다.
- **Face swap + inpainting** — 컷 해상도에서는 이음새가 대체로 보이지 않지만, 측면 얼굴과 128px 미만 얼굴에서는 무너집니다.
- **OCR name replacement** — 가로쓰기 말풍선 텍스트에서 동작합니다. 세로쓰기와 손글씨 효과음은 처리하지 못합니다.

## 보고서 · Write-up

- [기술 보고서 (PDF)](Report/REPORT.pdf) — 문제 정의, 단계별 방법론, 실험 결과
- [발표 자료 (PDF)](Report/PPT.pdf)

> 두 문서는 발표 시점 기록이라 현재 코드와 다른 서술이 있습니다. 최신 내용은 이 저장소를 기준으로 봐 주세요.
>
> *Both are a snapshot from the original presentation; where they disagree with the code, the repository wins.*

## Limitations and Future Work

- 원본과 대상의 포즈·표정 차이가 크면 style transfer 품질이 떨어집니다.
- 이건 딥페이크 파이프라인입니다. 동의 없이 실제 인물에게 사용하지 마시고, 변형한 웹툰 컷을 원본인 것처럼 배포하지 마세요. 크롤러와 데이터셋을 공개하지 않는 것도 같은 이유입니다.
- Invisible watermark 적용을 다음 과제로 보고 있습니다.

*Style-transfer quality still depends on the pose and expression gap between source and target. This is a deepfake pipeline — do not use it on real people without their consent, and do not publish altered webtoon panels as if they were official. Invisible watermarking is the next thing we want to try.*

## Credits & third-party code

이 저장소는 아래 프로젝트를 벤더링해 사용합니다. 원본 라이선스는 각 디렉터리에 그대로 보존되어 있으니 함께 지켜 주세요.

| 구성요소 | 출처 | 라이선스 |
|---|---|---|
| Style transfer | [JoJoGAN](https://github.com/mchong6/JoJoGAN) — Chong & Forsyth, *JoJoGAN: One Shot Face Stylization*, arXiv:2112.11641 | MIT (`JoJoGAN/LICENSE`) |
| GAN inversion | [encoder4editing (e4e)](https://github.com/omertov/encoder4editing) — Tov et al. | MIT (`JoJoGAN/e4e/LICENSE`) |
| Generator backbone | [stylegan2-pytorch](https://github.com/rosinality/stylegan2-pytorch), after NVIDIA StyleGAN2 | 상류 라이선스 참조 — CUDA op에는 NVIDIA 소스 이용 조건이 적용됩니다 |
| Face alignment | [dlib](http://dlib.net/) 68-point shape predictor | Boost Software License 1.0 |
| Face swap | [Segmind `faceswap-v3`](https://www.segmind.com/) — 호스팅 API | 상용 API |
| OCR | [Upstage Document AI](https://www.upstage.ai/) — 호스팅 API | 상용 API |
| Landmark detection | Face++ Detect (Megvii) — 호스팅 API | 상용 API |
| 폰트 | Freesentation (`settings/FONTS/`) | 배포처 이용 조건 참조 |

`JoJoGAN/jojogan_.py`는 상류 파일을 개조한 것입니다 (identity loss와 배치 실행 함수 추가).

## License

이 프로젝트를 위해 작성한 코드는 MIT License를 따릅니다 (`LICENSE` 참조). 벤더링한 서드파티 코드는 위 표의 각 라이선스를 그대로 따르며, README에 실린 웹툰 이미지는 이 라이선스의 대상이 아니고 저작권자에게 권리가 있습니다.

*The code written for this project is released under the MIT License. Vendored third-party code remains under its own license, listed above. The webtoon artwork shown in this README is not covered by this license.*

# GeoAI 기반 DEM 이상 탐지

가천대 AI P-실무프로젝트 3분반 7조. 공개 DEM(한국 90m, 네덜란드 AHN6 DTM 5m)에 합성 오류 4종(단차, 돌출·함몰, 보간 오류, 형상 왜곡)을 넣고, 규칙 기반 3종(MSA, 국소 편차, 적응형 임계값)과 딥러닝 분할 모델 3종(U-Net, DeepLabV3+, SegFormer)을 비교했습니다. 데이터 분할, 라벨 및 평가 기준은 [CONVENTIONS.md](CONVENTIONS.md)를 참고하세요.

## 최종 결과 (네덜란드 5m test, seed 42)

| 모델 | 픽셀 F1 | 객체 탐지 | 검토 면적 (오류 픽셀 90% 기준) |
|---|---|---|---|
| MSA | 11.0% | 35.0% | 88.8% |
| SegFormer (64 / 고도) | 75.9% | 31.8% | 7.5% |
| SegFormer (64 / 고도+음영기복도) | 78.7% | 32.5% | 6.0% |
| SegFormer (64 / 고도+경사도) | 75.6% | 37.9% | 13.4% |

- 정상 급경사 오탐은 한국 90m test에서 확인했습니다: 적응형 임계값 28.5% → SegFormer 0.06%.
- 합성 오류에 대한 결과이며, test 3블록(B01·B30·B32)과 seed 한 번으로 얻은 값입니다.

## 재현 순서 (네덜란드 5m)

데이터와 가중치(`*.pt`)는 Git에 올리지 않습니다. 공개 원본부터 아래 순서로 다시 만듭니다. 1~5단계 스크립트 안의 입력·출력 폴더는 실행 환경에 맞게 바꿉니다. 자세한 내용은 [evaluation_output_netherland/README.md](evaluation_output_netherland/README.md)에 있습니다.

| 단계 | 실행 | 결과 |
|---|---|---|
| 1. 원본 받기 | `evaluation_output_netherland/code/download_ahn.py` | AHN6 1km 타일 400장 (282장 사용) |
| 2. 합성 오류 | `nl_inject.py` | 5km 블록 16개 (분할: `evaluation_output_netherland/split/_ahn_split.csv`) |
| 3. 패치 | `nl_patches.py` → `nl_to_team_format.py` | `data/nl/` (64×64 패치, 웹 테스트 파일) |
| 4. 고도화 패치 | `nl_patches_enhanced.py 64`, `nl_patches_enhanced.py 128` | `data/nl/enhanced/` 5세트 |
| 5. 딥러닝 학습 | `notebooks/dem_models.ipynb` (`DATASET='nl'`, `PATCH_SIZE`, `USE_TERRAIN_CHANNELS`) | 모델별 `*_seed42_real.pt` |
| 6. 규칙 기반 | `notebooks/baseline.ipynb` (`resolution=(5.0, 5.0)`) | MSA |
| 7. validation 평가 | `eval_nl.py --root <저장소> --ckpt <가중치 폴더> --out <결과 폴더>` | 임계값, validation 지표 |
| 8. test 평가 | (저장소에 아직 없음) | 위 최종 결과 표 |

- 2채널 학습(64 / 고도+경사도, 64 / 고도+음영기복도): (저장소에 아직 없음)
- 네덜란드 국소 편차·적응형 임계값: (저장소에 아직 없음)

## 재현 순서 (한국 90m)

| 단계 | 실행 |
|---|---|
| 1. 분할 | `notebooks/preprocess_split.ipynb` |
| 2. 합성 오류·패치 | `notebooks/preprocess_errors.ipynb` |
| 3. MSA | `notebooks/baseline.ipynb` |
| 4. 국소 편차·적응형 임계값 | `python -m baseline_upgrade.run --legacy-threshold 0.25 --output outputs/baseline_upgrade` ([USAGE.md](baseline_upgrade/USAGE.md)) |
| 5. 딥러닝 학습 | `notebooks/dem_models.ipynb`의 한국 90m 버전 (커밋 `370df94`) |

노트북의 경로 변수(`DEM_RAW`, `DEM_OUT`, `DEM_META`, `PROJECT_DIR`)는 실행 환경에 맞게 바꿉니다.

## 프로젝트 구성

| 위치 | 내용 |
|---|---|
| [notebooks/](notebooks/) | 한국 전처리, MSA, 딥러닝 학습·추론 노트북 |
| [dem_pipeline.py](dem_pipeline.py) | 딥러닝 모델 생성, 학습 및 추론 함수 |
| [baseline_upgrade/](baseline_upgrade/) | 규칙 기반 고도화 (국소 편차, 적응형 임계값) |
| [evaluation_output_netherland/](evaluation_output_netherland/) | 네덜란드 데이터 생성·평가 코드와 결과 |
| [data/](data/) | 데이터를 넣는 위치와 형식 (데이터 자체는 Git에 없음) |
| [splits/](splits/) | 고정된 한국 도엽 분할 |
| [web/](web/) | FastAPI 추론 서버와 React·Leaflet 웹 화면 ([실행 안내](web/README.md)) |
| [MODEL_GUIDE.md](MODEL_GUIDE.md) | 학습 데이터 형식 및 모델 실행 안내 |
| [evaluation.ipynb](evaluation.ipynb), [EVALUATION_RESULTS.md](EVALUATION_RESULTS.md) | validation 중간 점검 기록 |

## 웹 시제품

학습한 `.pt`를 로컬 웹 서버에 연결해 DEM 한 장을 분석합니다. 기본 입력은 네덜란드 AHN 5m 단일 밴드 DEM(EPSG:28992 또는 EPSG:7415)이고, 한국 90m는 별도 서버 설정으로 실행합니다. 고도 1채널과 3채널(고도·경사도·음영기복도) 체크포인트를 지원하며, MSA는 웹에 연결되어 있지 않습니다. 예측은 검토 대상 후보이며 확정된 오류가 아닙니다. 실행 방법은 [web/README.md](web/README.md)를 참고하세요.

## 데이터 출처

- 네덜란드: AHN (Actueel Hoogtebestand Nederland), AHN6 DTM 5m — CC BY 4.0
- 한국: 국토지리정보원 수치표고모형 (90m)

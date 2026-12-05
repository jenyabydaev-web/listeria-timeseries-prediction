# 리스테리아 검출 예측 과제

2026-12-05 실행 및 점검 자료입니다. 모든 분석 데이터는 수업용 합성 데이터이며, 실제 운영 성능을 보장하지 않습니다.

## 최신 검토 자료

- [최종 실행 노트북](listeria_timeseries_prediction_eda_nested_cv_2026-12-05.ipynb)
- [전체 분석 결과 ZIP](listeria_final_results_eda_nested_cv_2026-12-05.zip)
- [한국어 과제 보고서 PDF](listeria_assignment_report_ko_2026-12-05.pdf)
- [합성 입력 XLSX](synthetic_listeria_weather_3x.xlsx)

## 검증 요약

- 3,000개 LIMS 검사행과 5,564개 일별 기상행을 사용했습니다.
- 60/20/20 시간순 train/validation/test 분할과 TimeSeriesSplit을 사용했습니다.
- 튜닝 대상 3개 모델에 내부 3-fold 파라미터 선택과 외부 3-fold 평가를 적용했습니다.
- 입력 데이터의 SHA-256 및 실행 환경 버전은 노트북과 PDF 보고서에 기록했습니다.
- ZIP에는 결과 그래프, 모델 지표, EDA 진단, nested CV fold 결과가 포함됩니다.

## 실행

노트북은 Google Colab에서 위에서 아래로 실행합니다. GitHub에서 합성 XLSX를 자동 다운로드하고, 다운로드에 실패하면 같은 파일을 직접 선택할 수 있습니다. 저장된 실행 결과 ZIP은 재계산 없이도 내려받아 확인할 수 있습니다.

## 해석 범위

자료는 합성이고 양성 비율이 낮습니다. 마지막 시험 구간의 검출 사례는 36건뿐이므로 결과는 교육용 비교로 해석하며, 현장 적용 전에는 독립된 실제 자료와 추가 검증이 필요합니다.

## 문제 정의 - "무엇을 해결하려고 하는가??"

**목표**: 서울시 싱크홀 발생을 미리 예측하여 시민 안전을 보호하자!

**핵심 배경 지식**:

- 서울 싱크홀의 73%가 지하철역 반경 500m 내에서 발생
- 깊이 25m 이상에서는 발생률이 3.2배 증가
- 30년 이상 노후 상수도관 주변에서 발생률 280% 증가

이는 단순히 "어디서 싱크홀이 날까?"를 맞추는 게임이 아니라, **과학적 데이터를 바탕으로 위험을 미리 감지하는 시스템**을 만드는 것입니다.

---

## 📊 2. 데이터 수집 - "어떤 정보가 필요한가?"

### 지하 구조 관련 데이터

```
1. 지하철 정거장 깊이 → 깊을수록 지반 불안정
2. 노선 정보 → 오래된 호선일수록 노후화 위험
3. 승하차 인원수 → 사람이 많으면 하중 증가

```

### 상수도 시설 데이터

```
4. 상수도관 재질 → 주철관이 PVC관보다 4.2배 위험
5. 설치 연도 → 30년 이상은 고위험
6. 급수량 → 물 사용량이 많으면 관 노후화 가속

```

### 환경 데이터

```
7. 강수량 → 장마철엔 평소보다 8.4배 위험
8. 기온 → 온도 변화로 지반 수축/팽창
9. 습도 → 지하수위 변동에 영향

```

### 공사/교통 데이터

```
10. 굴착 깊이 → 깊이 판 공사 구역은 4.8배 위험
11. 시설물 종류 → 건물 하중
12. 교통량 → 도로 하중

```

**🤔 왜 이렇게 많은 데이터가 필요할까?**
싱크홀은 한 가지 원인으로만 발생하지 않습니다. 지하 구조, 물, 날씨, 공사 등이 **복합적으로 작용**하기 때문에 다양한 데이터를 모아야 정확한 예측이 가능합니다.

---

## 🔧 3. 데이터 전처리 - "데이터를 깨끗하게 만들기"

### 3-1. 결측치 처리

```python
# 예시: 강수량 데이터에 빈 값이 있을 때
rainfall_data.fillna(rainfall_data.mean(), inplace=True)  # 평균값으로 채우기

```

### 3-2. 데이터 통합

15개의 서로 다른 데이터 소스를 하나로 합치는 작업입니다.

```python
# 예시: 지하철역 데이터 + 상수도관 데이터 합치기
merged_data = pd.merge(subway_data, water_pipe_data, on='지역코드')

```

### 3-3. 스키마 정리

```python
# 필요한 컬럼만 선택
selected_columns = ['위도', '경도', '지하철깊이', '상수도관나이', '강수량', '싱크홀발생여부']
clean_data = raw_data[selected_columns]

```

### 3-4. 데이터 불균형 해결

싱크홀이 발생한 곳은 적고, 발생하지 않은 곳은 많습니다. 이를 균형있게 맞춰줘야 합니다.

**오버샘플링**: 싱크홀 발생 데이터를 인위적으로 늘리기
**언더샘플링**: 정상 데이터를 줄이기

---

## 🧠 4. 데이터 모델링 - "컴퓨터가 패턴을 학습하게 하기"

### 모델 선택 이유

1. **Random Forest**: 여러 개의 결정트리를 조합 → 안정적
2. **XGBoost**: 성능이 뛰어난 부스팅 알고리즘
3. **Neural Network**: 복잡한 패턴도 학습 가능

### 하이퍼파라미터 튜닝

```python
# 예시: Random Forest 설정 최적화
param_grid = {
    'n_estimators': [100, 200, 300],  # 트리 개수
    'max_depth': [10, 20, 30],        # 트리 깊이
    'min_samples_split': [2, 5, 10]   # 분할 최소 샘플 수
}

```

---

## 🎯 5. ML 모델 훈련 및 검증 - "Azure 클라우드 활용"

### 5-1. Azure Machine Learning Studio 사용

```
AutoML 기능으로 50개 모델을 자동으로 비교
→ 가장 성능 좋은 모델을 자동 선택

```

### 5-2. 앙상블 모델

```
Random Forest + XGBoost + Neural Network를 조합
→ 각 모델의 장점을 결합하여 더 정확한 예측

```

### 5-3. 교차 검증 (5-Fold Cross Validation)

```
데이터를 5등분해서 4개로 훈련, 1개로 테스트
→ 이를 5번 반복하여 모델의 안정성 확인

```

### 5-4. 특성 공학 (Feature Engineering)

중요한 특성들을 조합해서 새로운 특성을 만듭니다:

```python
# 지질 특성 벡터 생성
geological_risk = (ground_composition * 0.3 +
                  bedrock_depth * 0.7)

# 인프라 밀도 계산
infrastructure_density = (underground_facilities +
                         road_load) / area

# 환경 지수
environmental_index = rainfall * humidity_factor

# 공사 영향도
construction_impact = construction_scale * distance_factor * duration_factor

```

### 5-5. 모델 평가 기준

- **RMSE < 5.0**: 예측 오차가 5.0 이하
- **위험지역 탐지율 95%**: 실제 위험한 곳의 95%를 찾아냄
- **거짓 양성률 5% 이하**: 안전한 곳을 위험하다고 잘못 판단하는 비율
- **실시간 추론 500ms 이내**: 결과를 0.5초 안에 제공

---

## 📈 6. 데이터 시각화 - "결과를 눈으로 보기"

### 지도 시각화

```python
import folium

# 서울시 지도에 위험도를 색깔로 표시
seoul_map = folium.Map(location=[37.5665, 126.9780])

# 위험도에 따라 색깔 구분
for location in risk_locations:
    color = 'red' if location['risk'] > 0.8 else 'yellow' if location['risk'] > 0.5 else 'green'
    folium.CircleMarker(
        location=[location['lat'], location['lng']],
        color=color,
        radius=location['risk'] * 10
    ).add_to(seoul_map)

```

### 군집화 시각화

새로운 지역이 어떤 위험 그룹에 속하는지 보여줍니다.

---

## 🔍 7. RAG 지식베이스 구성 - "AI가 전문 지식을 활용하게 하기"

### RAG란?

**Retrieval-Augmented Generation**: AI가 답변할 때 관련 문서를 먼저 찾아보고 그 정보를 바탕으로 답변하는 기술

### 7-1. Azure Blob Storage - "문서 저장소"

```
📁 지역별 위험도 보고서 (PDF)
📁 공사현황 주간보고 (DOCX)
📁 과거사고 사례분석 (JSON)
📁 전문가 위험평가 (MD)

```

### 7-2. Azure OpenAI Embeddings - "문서를 숫자로 변환"

```python
# 문서 내용을 벡터(숫자 배열)로 변환
document_vector = openai.embeddings.create(
    input="지하철 2호선 강남역 주변 싱크홀 위험도 분석",
    model="text-embedding-ada-002"
)

```

### 7-3. Azure Cognitive Search - "지능형 검색"

사용자가 "강남역 근처 위험한가요?"라고 물으면:

1. 키워드 검색: "강남역" 관련 문서 찾기
2. 벡터 검색: 의미적으로 유사한 문서 찾기
3. 재순위: 가장 관련성 높은 문서 순서로 정렬

---

## 🌐 8. 실시간 서비스 구현 - "사용자에게 서비스 제공"

### 8-1. Azure OpenAI Service (GPT-4)

```python
# 사용자 질문 처리 예시
user_question = "을지로3가역 근처에 공사하는데 안전한가요?"

# RAG로 관련 문서 찾기
relevant_docs = search_knowledge_base(user_question)

# GPT-4가 문서 내용을 바탕으로 답변 생성
response = openai.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "system", "content": f"다음 문서를 참고해서 답변해주세요: {relevant_docs}"},
        {"role": "user", "content": user_question}
    ]
)

```

### 8-2. Azure Container Instance - "모델 서빙"

```python
# 좌표를 입력받으면 위험도 점수 반환
@app.route('/predict', methods=['POST'])
def predict_risk():
    lat = request.json['latitude']
    lng = request.json['longitude']

    # ML 모델로 위험도 예측
    risk_score = ml_model.predict([[lat, lng, other_features]])

    return {'risk_score': risk_score, 'risk_level': get_risk_level(risk_score)}

```

### 8-3. Azure Static Web Apps - "웹 인터페이스"

React로 만든 사용자 친화적인 웹페이지:

```jsx
// 지도에 위험도 표시
const Map = () => {
  const [riskData, setRiskData] = useState([]);

  useEffect(() => {
    // API에서 위험도 데이터 가져오기
    fetch('/api/risk-data')
      .then(response => response.json())
      .then(data => setRiskData(data));
  }, []);

  return (
    <AzureMap>
      {riskData.map(point => (
        <RiskMarker
          key={point.id}
          position={[point.lat, point.lng]}
          riskLevel={point.risk}
        />
      ))}
    </AzureMap>
  );
};

```

---

## 🔄 전체 파이프라인 흐름 요약

```
1. 데이터 수집 (15개 소스)
   ↓
2. 데이터 전처리 (정제, 통합, 균형 맞추기)
   ↓
3. ML 모델 훈련 (Azure AutoML + 앙상블)
   ↓
4. 모델 검증 (교차검증, 성능 평가)
   ↓
5. 지식베이스 구축 (RAG용 문서 저장)
   ↓
6. 실시간 서비스 배포 (API + 웹앱)
   ↓
7. 사용자 서비스 (지도 시각화 + AI 질답)

```

## 💡 핵심 포인트

1. **단계별 접근**: 각 단계가 다음 단계의 기반이 됨
2. **클라우드 활용**: Azure 서비스로 확장성과 안정성 확보
3. **AI 융합**: 전통적인 ML + 최신 LLM 기술 결합
4. **실용성 중시**: 실제 시민이 사용할 수 있는 서비스 구현

이렇게 구성된 파이프라인은 **과학적 데이터 분석**과 **최신 AI 기술**을 결합하여 실제 사회 문제를 해결하는 완전한 솔루션입니다. 각 단계는 독립적으로도 의미가 있지만, 전체가 연결되었을 때 진정한 가치를 발휘합니다.

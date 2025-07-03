# 데이터베이스 설계 문서 - 이 길 어때? (싱크홀 안전 앱)

## 프로젝트 개요
서울시 싱크홀 위험 지역을 실시간으로 예측하고 안전한 경로를 안내하는 스마트 도시 안전 서비스

## 기술 환경
- **개발**: SQLite (./test.db)
- **프로덕션**: PostgreSQL + PostGIS
- **ORM**: SQLAlchemy
- **백엔드**: FastAPI

## 핵심 테이블 설계

### 1. users (사용자)
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    
    -- 약관 동의 (개인정보보호법 준수)
    service_terms_agreed BOOLEAN DEFAULT FALSE NOT NULL,
    privacy_policy_agreed BOOLEAN DEFAULT FALSE NOT NULL,
    location_consent_agreed BOOLEAN DEFAULT FALSE NOT NULL,
    marketing_consent_agreed BOOLEAN DEFAULT FALSE NOT NULL,
    terms_agreed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2. locations (위치 정보)
```sql
CREATE TABLE locations (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255),
    latitude FLOAT NOT NULL,
    longitude FLOAT NOT NULL,
    address VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3. risk_predictions (위험도 예측)
```sql
CREATE TABLE risk_predictions (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    latitude FLOAT NOT NULL,
    longitude FLOAT NOT NULL,
    risk_score FLOAT NOT NULL,  -- 0.0~1.0 범위
    prediction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4. user_points (포인트 시스템)
```sql
CREATE TABLE user_points (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) NOT NULL UNIQUE,
    points INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5. point_history (포인트 이력)
```sql
CREATE TABLE point_history (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) NOT NULL,
    point_type VARCHAR(50) NOT NULL,  -- 'sinkhole_report', 'walking_route'
    points_earned INTEGER NOT NULL,
    description TEXT,
    earned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## SQLAlchemy 모델 (models.py)

```python
from sqlalchemy import Column, Integer, String, Float, DateTime, ForeignKey, Boolean, Text
from sqlalchemy.orm import relationship
from database import Base
from datetime import datetime

class User(Base):
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, index=True)
    username = Column(String(50), nullable=False)
    email = Column(String(100), unique=True, index=True, nullable=False)
    password = Column(String(255), nullable=False)
    
    # 약관 동의
    service_terms_agreed = Column(Boolean, default=False, nullable=False)
    privacy_policy_agreed = Column(Boolean, default=False, nullable=False)
    location_consent_agreed = Column(Boolean, default=False, nullable=False)
    marketing_consent_agreed = Column(Boolean, default=False, nullable=False)
    terms_agreed_at = Column(DateTime, default=datetime.utcnow)
    
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # 관계 설정
    predictions = relationship("RiskPrediction", back_populates="user", cascade="all, delete-orphan")
    points = relationship("UserPoints", back_populates="user", uselist=False, cascade="all, delete-orphan")
    point_history = relationship("PointHistory", back_populates="user", cascade="all, delete-orphan")

class Location(Base):
    __tablename__ = "locations"
    
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String, nullable=False)
    latitude = Column(Float, nullable=False)
    longitude = Column(Float, nullable=False)
    address = Column(String)
    created_at = Column(DateTime, default=datetime.utcnow)

class RiskPrediction(Base):
    __tablename__ = "risk_predictions"
    
    id = Column(Integer, primary_key=True, index=True)
    user_id = Column(Integer, ForeignKey("users.id"))
    latitude = Column(Float, nullable=False)
    longitude = Column(Float, nullable=False)
    risk_score = Column(Float, nullable=False)
    prediction_date = Column(DateTime, default=datetime.utcnow)
    
    user = relationship("User", back_populates="predictions")

class UserPoints(Base):
    __tablename__ = "user_points"
    
    id = Column(Integer, primary_key=True, index=True)
    user_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    points = Column(Integer, default=0)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    user = relationship("User", back_populates="points")

class PointHistory(Base):
    __tablename__ = "point_history"
    
    id = Column(Integer, primary_key=True, index=True)
    user_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    point_type = Column(String(50), nullable=False)
    points_earned = Column(Integer, nullable=False)
    description = Column(Text)
    earned_at = Column(DateTime, default=datetime.utcnow)
    
    user = relationship("User", back_populates="point_history")
```

## 환경별 데이터베이스 설정

```python
# database.py
TESTING_MODE = os.getenv("TESTING_MODE", "false").lower() == "true"

if TESTING_MODE:
    # SQLite (개발/테스트)
    SQLALCHEMY_DATABASE_URL = "sqlite:///./test.db"
    engine = create_engine(
        SQLALCHEMY_DATABASE_URL, 
        connect_args={"check_same_thread": False}
    )
else:
    # PostgreSQL (프로덕션)
    POSTGRES_HOST = os.getenv("POSTGRES_HOST", "localhost")
    POSTGRES_PORT = os.getenv("POSTGRES_PORT", "5432")
    POSTGRES_DB = os.getenv("POSTGRES_DB", "your_database")
    POSTGRES_USER = os.getenv("POSTGRES_USER", "your_user")
    POSTGRES_PASSWORD = os.getenv("POSTGRES_PASSWORD", "your_password")
    
    SQLALCHEMY_DATABASE_URL = f"postgresql://{POSTGRES_USER}:{POSTGRES_PASSWORD}@{POSTGRES_HOST}:{POSTGRES_PORT}/{POSTGRES_DB}"
    engine = create_engine(SQLALCHEMY_DATABASE_URL)
```

## 핵심 인덱스 설계

```sql
-- 성능 최적화 인덱스
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_risk_predictions_user ON risk_predictions(user_id);
CREATE INDEX idx_risk_predictions_location ON risk_predictions(latitude, longitude);
CREATE INDEX idx_user_points_user ON user_points(user_id);
CREATE INDEX idx_point_history_user_type ON point_history(user_id, point_type);
CREATE INDEX idx_locations_coordinates ON locations(latitude, longitude);
```

## 포인트 시스템 로직

```python
# 포인트 적립 규칙
POINT_RULES = {
    "sinkhole_report": 100,    # AI가 70% 이상 확률로 싱크홀 판정
    "walking_route": 50,       # 안전 경로 이용
    "daily_login": 10          # 일일 첫 로그인
}

async def award_points(user_id: int, point_type: str, description: str = ""):
    points_to_add = POINT_RULES.get(point_type, 0)
    
    # 포인트 이력 추가
    point_record = PointHistory(
        user_id=user_id,
        point_type=point_type,
        points_earned=points_to_add,
        description=description
    )
    db.add(point_record)
    
    # 총 포인트 업데이트
    user_points = db.query(UserPoints).filter_by(user_id=user_id).first()
    if not user_points:
        user_points = UserPoints(user_id=user_id, points=0)
        db.add(user_points)
    
    user_points.points += points_to_add
    await db.commit()
```

## 외부 데이터 연동

### OSM 데이터 (PostgreSQL + PostGIS)
```sql
-- 실제 사용되는 OSM 쿼리
SELECT 
    osm_id, highway, name,
    ST_AsGeoJSON(ST_Transform(way, 4326)) as geometry
FROM planet_osm_line 
WHERE highway IN ('footway', 'residential', 'pedestrian', 'path', 'cycleway')
  AND way && ST_Transform(ST_MakeEnvelope(126.7, 37.4, 127.2, 37.7, 4326), 3857)
LIMIT 5000;
```

### 건설공사 데이터 (CSV)
```python
# main.py에서 CSV 파일 로드
def load_construction_data():
    try:
        df = pd.read_csv("data/서울_건설공사정보_20241018.csv", encoding='utf-8')
        # 위도, 경도, 지오코딩주소 컬럼 활용
        return df[['위도', '경도', '지오코딩주소']].to_dict('records')
    except FileNotFoundError:
        # 더미 데이터 생성
        return generate_dummy_construction_data()
```

## 데이터 보안 및 개인정보보호

### 위치정보 처리 원칙
- **수집 목적**: 싱크홀 위험도 예측, 안전 경로 안내
- **보유 기간**: 실시간 처리 후 즉시 파기 (예측 결과만 저장)
- **동의 체크**: location_consent_agreed 필드로 확인

### 비밀번호 보안
```python
# auth.py
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def get_password_hash(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)
```

## API 연동 예시

### 위험도 예측 API
```python
@app.post("/predict-risk", response_model=RiskResponse)
async def predict_risk(
    request: LocationRequest, 
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db)
):
    # 위치정보 동의 확인
    if not current_user.location_consent_agreed:
        raise HTTPException(status_code=403, detail="위치정보 이용 동의가 필요합니다")
    
    # 위험도 계산 (AI 모델)
    risk_score = calculate_risk_score(request.latitude, request.longitude)
    
    # 예측 결과 저장
    prediction = RiskPrediction(
        user_id=current_user.id,
        latitude=request.latitude,
        longitude=request.longitude,
        risk_score=risk_score
    )
    db.add(prediction)
    db.commit()
    
    return RiskResponse(
        latitude=request.latitude,
        longitude=request.longitude,
        risk_score=risk_score,
        risk_level=get_risk_level(risk_score),
        message=f"위험도: {risk_score:.1%}"
    )
```

---

## 개발 가이드

### 1. 개발 환경 설정
```bash
# 환경변수 설정 (.env 파일)
TESTING_MODE=true  # 개발시 SQLite 사용
POSTGRES_HOST=localhost
POSTGRES_DB=your_database
POSTGRES_USER=your_user
POSTGRES_PASSWORD=your_password
```

### 2. 데이터베이스 초기화
```python
# database.py에서 테이블 생성
from database import engine, Base
from models import User, Location, RiskPrediction, UserPoints, PointHistory

# 모든 테이블 생성
Base.metadata.create_all(bind=engine)
```

### 3. 개발용 더미 데이터 생성
```python
async def create_test_data(db: Session):
    # 테스트 사용자 생성
    test_user = User(
        username="test_user",
        email="test@example.com",
        password=get_password_hash("test123"),
        service_terms_agreed=True,
        privacy_policy_agreed=True,
        location_consent_agreed=True,
        marketing_consent_agreed=False
    )
    db.add(test_user)
    db.commit()
    db.refresh(test_user)
    
    # 포인트 시스템 초기화
    user_points = UserPoints(user_id=test_user.id, points=500)
    db.add(user_points)
    
    # 포인트 이력 생성
    point_history = PointHistory(
        user_id=test_user.id,
        point_type="sinkhole_report",
        points_earned=100,
        description="테스트 싱크홀 신고"
    )
    db.add(point_history)
    
    # 더미 위험도 예측 데이터
    risk_prediction = RiskPrediction(
        user_id=test_user.id,
        latitude=37.5665,
        longitude=126.9780,
        risk_score=0.75
    )
    db.add(risk_prediction)
    
    db.commit()
    print("✅ 테스트 데이터 생성 완료")
```

### 4. 데이터베이스 세션 관리
```python
# database.py
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# 사용 예시 (main.py)
@app.post("/users/", response_model=UserResponse)
async def create_user(user: UserCreate, db: Session = Depends(get_db)):
    # 데이터베이스 작업
    db_user = User(**user.dict())
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    return db_user
```

### 5. 마이그레이션 (프로덕션 배포시)
```python
# 새로운 컬럼 추가 예시
def upgrade_database():
    """데이터베이스 스키마 업그레이드"""
    try:
        # 예: users 테이블에 새 필드 추가
        engine.execute("""
            ALTER TABLE users 
            ADD COLUMN IF NOT EXISTS phone_number VARCHAR(20);
        """)
        print("✅ 데이터베이스 업그레이드 완료")
    except Exception as e:
        print(f"❌ 마이그레이션 실패: {e}")
```

### 6. 성능 모니터링
```python
# 느린 쿼리 확인
def check_slow_queries():
    """성능 문제가 있는 쿼리 확인"""
    with engine.connect() as conn:
        # PostgreSQL용 (프로덕션)
        if "postgresql" in str(engine.url):
            result = conn.execute("""
                SELECT query, calls, total_time, mean_time 
                FROM pg_stat_statements 
                ORDER BY total_time DESC 
                LIMIT 10;
            """)
            return result.fetchall()
        else:
            print("SQLite 환경에서는 쿼리 통계를 제공하지 않습니다")
            return []
```

### 7. 백업 및 복구
```bash
# PostgreSQL 백업 (프로덕션)
pg_dump -h localhost -U your_user -d your_database > backup_$(date +%Y%m%d).sql

# SQLite 백업 (개발)
cp test.db backup_test_$(date +%Y%m%d).db
```


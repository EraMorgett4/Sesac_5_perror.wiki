## 📑 목차
1.
2.


## 🚨 문제 해결

### 자주 발생하는 오류
1. **포트 충돌**: 8000, 3000 포트가 사용 중인 경우
   ```bash
   lsof -i :8000  # 포트 사용 프로세스 확인
   kill -9 <PID>  # 프로세스 종료
   ```

2. **Azure 서비스 연결 실패**: API 키와 엔드포인트 확인
   ```bash
   # 연결 테스트
   curl -H "Ocp-Apim-Subscription-Key: YOUR_KEY" \
     "https://your-resource.openai.azure.com/openai/deployments?api-version=2024-02-01"
   ```

3. **데이터베이스 연결 실패**: PostgreSQL 서비스 상태 확인
   ```bash
   sudo systemctl status postgresql  # Ubuntu
   brew services list | grep postgres  # macOS
   ```


***
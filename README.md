# DAILY BRIEF
1. GitHub에서 공개 저장소 daily-brief 생성 (무료 Pages 사용).
2. ZIP 압축을 풀고 모든 파일을 저장소 루트에 업로드. 숨김 폴더 .github/workflows/brief.yml도 반드시 포함.
3. https://aistudio.google.com/apikey 에서 무료 사용 가능한 Gemini API 키 발급. 유료 결제 연결하지 않기.
4. 저장소 Settings > Secrets and variables > Actions > New repository secret: GEMINI_API_KEY 입력. 필요시 Variables에 GEMINI_MODEL 설정.
5. Settings > Pages > Build and deployment > Source: GitHub Actions 선택.
6. Actions > Daily Brief > Run workflow 실행. 성공 후 Settings > Pages에서 사이트 주소 확인.
7. 자동 실행은 UTC 10시/22시 (한국 19시/07시). 지연 가능. 수동 실행은 직전 완료된 12시간 구간을 수집하며 기존 기록은 덮어쓰지 않음.

제약: RSS 및 Google News 검색에 노출된 기사만 수집. 일부는 원문 대신 Google News 경유 링크, 본문 접근 불가 시 RSS 발췌 사용. RSS 주소 및 모델 무료 제공 여부는 실제 실행으로 확인 필요. API 오류(429 포함) 발생 시 작업 실패로 종료하고 기존 기록 유지. 결제 미연결 상태에서만 무료 보장에 가까움. 기사 수가 많으면 무료 한도 또는 30분 제한으로 실패 가능. 공개 저장소에 요약 및 링크가 저장됨. GitHub 공개 저장소는 장기간 활동 없으면 예약 작업이 비활성화될 수 있음. API 키를 코드에 넣지 말 것. 실시간 외부 API 통합 테스트는 수행하지 않음.

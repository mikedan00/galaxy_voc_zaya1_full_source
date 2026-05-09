# Streamlit Cloud 배포 가이드

## 1) GitHub 업로드

```powershell
git init
git add .
git commit -m "Add ZAYA1-8B and VOC insight report"
git branch -M main
git remote add origin https://github.com/<USER>/<REPO>.git
git push -u origin main
```

## 2) Streamlit Cloud 설정

- Main file path: `app.py`
- Python: 3.11 또는 3.12 권장
- Secrets에 `.streamlit/secrets.toml.example` 내용을 복사한 뒤 `HF_TOKEN`만 실제 값으로 변경합니다.

```toml
HF_TOKEN = "hf_새로발급한토큰"
LLM_ENGINE = "hf_api"
HF_ROUTER_MODEL = "Zyphra/ZAYA1-8B"
HF_MODEL_CANDIDATES = "Zyphra/ZAYA1-8B,Zyphra/ZAYA1-74B-preview,google/gemma-4-26B-A4B-it:deepinfra,google/gemma-4-26B-A4B-it:novita,google/gemma-4-31B-it:deepinfra,google/gemma-4-31B-it:together,Qwen/Qwen3.5-9B:together,Qwen/Qwen2.5-7B-Instruct:together"
HF_MAX_TOKENS = "2200"
HF_TEMPERATURE = "0.15"
```

## 3) 배포 주의사항

- 이 배포용 기본 구조는 HF Router API 호출 방식입니다.
- Streamlit Cloud에서 74B 모델을 직접 다운로드해 로컬 추론하지 않습니다.
- HF Router에서 특정 모델/provider가 지원되지 않으면 앱의 연결 시도 로그에 오류가 표시됩니다. 이 경우 Fallback 후보에 사용 가능한 provider suffix를 직접 추가하세요.
- `.env`와 실제 HF 토큰은 GitHub에 올리지 마세요.

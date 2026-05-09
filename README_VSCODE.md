# VS Code 로컬 실행 가이드

## 1) 압축 해제 후 폴더 열기

VS Code에서 이 폴더를 엽니다.

## 2) 가상환경 생성 및 설치

PowerShell에서 실행합니다.

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

로컬 모델/Transformers 실험까지 하려면 다음도 설치합니다.

```powershell
pip install -r requirements-local.txt
```

## 3) 환경변수 설정

```powershell
copy .env.example .env
notepad .env
```

`.env`에서 최소한 `HF_TOKEN`을 실제 토큰으로 변경하세요.

## 4) 실행

```powershell
python scripts/check_env.py
streamlit run app.py
```

또는 다음 스크립트를 실행합니다.

```powershell
.\run_vscode_local.ps1
```

## 5) 주요 추가 기능

- 모델 선택 목록에 `Zyphra/ZAYA1-8B` 추가
- 모델 선택 목록에 `Zyphra/ZAYA1-74B-preview` 추가
- `📑 VOC 요약·인사이트 리포트 생성` 버튼 추가
- AI 연결 실패 시 `⚙️ AI 없이 기본 VOC 리포트 생성` 가능
- Markdown/DOCX/ZIP 다운로드 지원

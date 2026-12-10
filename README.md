# 쥬리서포트 원격지원 다운로드

설치 파일 공식 배포 저장소입니다.

## 다운로드 페이지
- **웹 다운로드 센터**: https://remote-controlserver-production.up.railway.app/download
- **상담원 웹 뷰어**: https://remote-controlserver-production.up.railway.app/

## 직접 다운로드 (최신 버전)
- **고객용 Windows 에이전트**: https://github.com/jurisupport/jurisupport-remote-releases/releases/latest/download/JuriSupport-Remote-x64.exe
- **상담원용 Windows 콘솔**: https://github.com/jurisupport/jurisupport-remote-releases/releases/latest/download/JuriSupport-Console-win-x64.exe
- **상담원용 Mac 콘솔 (Apple Silicon)**: https://github.com/jurisupport/jurisupport-remote-releases/releases/latest/download/JuriSupport-Console-mac-arm64.zip

## 원클릭 설치 명령어
### 고객용 (Windows PowerShell)
```powershell
irm https://remote-controlserver-production.up.railway.app/install.ps1 | iex
```

### 상담원용 (Windows PowerShell)
```powershell
irm https://remote-controlserver-production.up.railway.app/install-console.ps1 | iex
```

### 상담원용 (Mac 터미널)
```bash
curl -fsSL https://remote-controlserver-production.up.railway.app/install-console.sh | bash
```

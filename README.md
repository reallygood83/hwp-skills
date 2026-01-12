# 🔓 HWP 스킬 - 한글 문서 변환기

> **한글 문서(HWP/HWPX)를 Claude가 읽을 수 있게 해주는 마법의 열쇠** 🗝️

---

## 🎯 이게 뭔가요?

이 스킬은 마치 **"외국인 친구에게 한글 문서를 읽어주는 통역사"** 같은 역할을 합니다!

### 비유로 이해하기

생각해보세요:
- 📄 **HWP 파일** = 암호화된 비밀 일기장
- 🤖 **Claude** = 똑똑하지만 한글 문서를 못 여는 외국인
- 🔧 **이 스킬** = 비밀 일기장을 열 수 있는 마스터 키

Claude에게 HWP 파일을 주면 원래는 "이게 뭐지?" 하고 멍하니 있었는데,
이 스킬을 설치하면 **"아! 이건 박달초등학교 디지털 교육 계획서군요!"** 하고 읽어줍니다.

---

## ⚡ 주요 기능

### 🏠 HWP (한글 5.0) 지원
오래된 한옥집 같은 복잡한 구조도 척척 해석!

```
📦 HWP 파일 구조
├── 🔐 OLE 압축 컨테이너 (자물쇠)
├── 📝 BodyText (본문 내용)
├── 📊 표 데이터
└── 🖼️ 이미지 (선택적 추출)
```

### 🏢 HWPX (신형 한글) 지원
현대식 아파트처럼 깔끔한 XML 기반 구조!

```
📦 HWPX 파일 구조
├── 📁 ZIP 압축 파일 (상자)
├── 📜 XML 문서들 (설명서)
└── 🎨 리소스 파일들
```

### 📤 출력 형식

| 형식 | 설명 | 사용 예 |
|------|------|---------|
| **TXT** | 순수 텍스트 | 빠른 내용 확인 |
| **HTML** | 표 구조 유지 | 웹 페이지 변환 |
| **Markdown** | 마크다운 표 | 옵시디언, 노션 활용 |

---

## 📥 설치 방법

### 1단계: 다운로드
[Releases](https://github.com/reallygood83/hwp-skills/releases)에서 `hwp-converter.zip` 다운로드

### 2단계: Claude에 업로드
1. Claude 열기
2. **Settings** → **Capabilities** → **Skills** 이동
3. **Upload Skill** 클릭
4. zip 파일 업로드

> 💡 **팁**: 마치 스마트폰에 앱을 설치하는 것과 같아요!

---

## 💬 사용 방법

HWP/HWPX 파일을 업로드하고 자연스럽게 요청하세요:

```
이 HWP 파일을 텍스트로 변환해줘
이 문서에 뭐라고 쓰여있어?
이 HWP 파일 요약해줘
이 문서를 HTML로 변환해서 보여줘
이 문서를 마크다운으로 바꿔줘
```

### 실제 동작 예시

```
사용자: "2025년 디지털 교육 계획서.hwp" 파일 업로드 + "이거 요약해줘"

Claude: 📄 문서 분석 완료!

이 문서는 박달초등학교의 2025년 디지털 창의역량 교육 실천학교 운영계획서입니다.

주요 내용:
1. 운영 주제: AI와 함께하는 슬기로운 디지털 활용교육
2. 학교: 박달초등학교 (공립 초등학교)
3. 교장: 류근영
...
```

---

## 🔧 기술 구조 (개발자용)

### 아키텍처 비유

```
HWP 파일
    │
    ▼
┌──────────────────────────────────────┐
│  🏰 자체 OLE 파서 (ole.py)            │
│  └─ 외부 라이브러리 없이 순수 Python!  │
└──────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────┐
│  🧩 파서 (parser.py)                  │
│  └─ 제어 문자 처리, 표 구조 해석       │
└──────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────┐
│  📝 TXT / 🌐 HTML / ⬇️ Markdown       │
└──────────────────────────────────────┘
```

### 의존성

| 기능 | 필요 라이브러리 |
|------|-----------------|
| 기본 변환 | **없음!** (순수 Python) |
| 이미지 추출 | Pillow (선택) |

```bash
# 이미지 추출이 필요한 경우만
pip install Pillow
```

---

## 📁 프로젝트 구조

```
hwp-skills/
├── README.md              # 이 파일
├── LICENSE.md             # MIT 라이선스
└── hwp-converter/
    ├── SKILL.md           # Claude 스킬 정의
    ├── scripts/
    │   ├── hwp5/          # HWP 5.x 변환기
    │   │   ├── converter.py
    │   │   ├── ole.py     # 자체 OLE 파서
    │   │   ├── parser.py  # 레코드 파서
    │   │   └── extract_images.py
    │   └── hwpx/          # HWPX 변환기
    │       └── converter.py
    └── tests/
        └── test_conversion_logic.py
```

---

## 🧪 로컬 테스트

```bash
# HWPX 파일 변환
cd hwp-converter
python -m scripts.hwpx.converter 문서.hwpx output.txt

# HWP 파일 변환
python -m scripts.hwp5.converter 문서.hwp output.txt --format md

# 이미지 추출
python -m scripts.hwp5.extract_images 문서.hwp ./images/
```

---

## 🤝 기여하기

버그 발견, 기능 제안, PR 모두 환영합니다!

1. Fork
2. 브랜치 생성 (`git checkout -b feature/amazing`)
3. 커밋 (`git commit -m 'Add amazing feature'`)
4. Push (`git push origin feature/amazing`)
5. Pull Request

---

## 📜 라이선스

MIT License - 자세한 내용은 [LICENSE.md](LICENSE.md) 참고

### 감사의 글

- **원작자**: [ychoi-kr/claude-hwp-converter-skill](https://github.com/ychoi-kr/claude-hwp-converter-skill)
- **한컴오피스**: HWP 파일 형식 명세 v5.0
- **pyhwp**: 제어 문자 감지 알고리즘 참고
- **olefile**: OLE 파일 형식 파싱 참고

---

## 💡 자주 묻는 질문 (FAQ)

### Q: 왜 외부 라이브러리가 필요 없나요?
A: 이 스킬은 **자체 OLE 파서**를 포함하고 있어요!
마치 스위스 군용 칼처럼, 필요한 도구를 모두 내장하고 있습니다. 🔪

### Q: 모든 HWP 파일이 변환되나요?
A: HWP 5.x 이상 버전을 지원합니다.
아주 오래된 HWP 3.x 파일은 지원하지 않아요. (하지만 그런 파일은 이제 거의 없죠!)

### Q: 이미지도 추출되나요?
A: 네! 다만 `Pillow` 라이브러리가 필요합니다.
BMP 이미지는 자동으로 PNG로 변환됩니다.

### Q: 표도 제대로 나오나요?
A: 물론이죠! 셀 병합(colspan/rowspan)까지 지원합니다.
HTML과 Markdown 형식으로 깔끔하게 출력됩니다.

---

**Made with ❤️ for Korean Document Accessibility**

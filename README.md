# 해오름드론항공 공식 블로그

> 🚁 전남 고흥의 농업·산업·교육용 드론 전문기업
> [eftdrone.com](https://eftdrone.com)

## 📍 라이브 사이트

👉 **https://bingo120212-cloud.github.io/hap-blog/**

## 🤖 자동 생성 시스템

본 블로그는 **[HAP V6 자동화 에이전트](https://github.com/bingo120212-cloud/hap-automation)** 의
`blog-agent V2` + `jekyll-local publisher` 로 매주 자동 게시됩니다.

### 생성 흐름
```
1. blog-agent (Node.js)가 카테고리·주제 선정
2. Claude API (claude-haiku-4-5) 가 한국어 본문 1500~2500자 생성
3. SEO 메타데이터 (제목·설명·태그) 자동 생성
4. Jekyll _posts 폴더에 저장
5. git push → GitHub Pages 자동 배포 (1~2분)
```

### 비용
- 1편: 약 ₩17 (Claude API)
- 월 13편 (주 3회): 약 ₩220
- 월 30편 (일 1편): 약 ₩500

## 🎨 카테고리

- 🌾 **농업 드론 활용** — 방제 시기·약제·작물별 가이드
- 🛒 **제품 소개** — HV20·HG-240·E616P 비교·실측
- 🎓 **교육 정보** — 조종자 자격·교육생 후기
- 💡 **기술 트렌드** — 자율주행·AI 드론·정밀 농업
- 🏛 **정부 지원** — 뿌리·소부장·청년기업 바우처

## 📅 발행 일정

| 요일 | 카테고리 |
|---|---|
| 월 09:00 | 농업 드론 활용 |
| 수 09:00 | 제품 소개 / 기술 트렌드 |
| 금 09:00 | 교육 정보 / 정부 지원 |

## 🛠 로컬에서 미리보기 (개발자용)

```bash
gem install jekyll bundler
bundle exec jekyll serve
# → http://localhost:4000/hap-blog/
```

## 📞 연락처

- 📧 cs@eftdrone.com
- 🌐 eftdrone.com
- 📍 전남 고흥

---

*© 2026 (주)해오름드론항공 · ISO 9001/14001/45001 · KIAST 정비능력 인증*

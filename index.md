---
layout: default
title: 해오름드론항공 블로그
---

# 🚁 해오름드론항공 블로그

전남 고흥의 **농업·산업·교육용 드론 전문기업** (주)해오름드론항공의
실전 인사이트·기술 트렌드·정부지원사업 정보를 매주 3회 업데이트합니다.

## 우리 회사

- 📍 **위치**: 전남 고흥 (드론 특화 지역)
- 🛡 **인증**: ISO 9001 · 14001 · 45001 · KIAST 정비능력 인증
- 🎓 **자격**: 산업용드론정비사 1급 (민간자격 2022-005540)
- 🚁 **주력 제품**: HV20 (농업방제) · HG-240 (정찰) · E616P (산업)
- 👥 **교육 실적**: 부안 교육생 461명 · 팩토리회원 638명

## 최근 글

<ul>
  {% for post in site.posts limit:20 %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <small>— {{ post.date | date: "%Y년 %m월 %d일" }}
      {% if post.category %} · {{ post.category }}{% endif %}</small>
    </li>
  {% endfor %}
</ul>

## 카테고리

- 🌾 **농업 드론 활용** — 방제 시기·약제·작물별 가이드
- 🛒 **제품 소개** — HV20·HG-240·E616P 비교·실측
- 🎓 **교육 정보** — 조종자 자격·교육생 후기
- 💡 **기술 트렌드** — 자율주행·AI 드론·정밀 농업
- 🏛 **정부 지원** — 뿌리·소부장·청년기업 바우처

## 연락처

- 🌐 **자사몰**: [eftdrone.com](https://eftdrone.com)
- 📧 **고객 지원**: cs@eftdrone.com
- 📞 **본사**: 전남 고흥

---

*본 블로그는 [HAP V6 자동화 에이전트 플랫폼](https://github.com/bingo120212-cloud/hap-automation)으로 매일 자동 생성됩니다.*

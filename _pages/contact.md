---
layout: page
title: Contact
permalink: /contact/
description: Get in touch with the PIER Lab at KIST.
nav: true
nav_order: 5
_styles: |
  .contact-language-switch { display: flex; gap: .25rem; width: fit-content; padding: .25rem; background: #eef0ff; border-radius: 8px; margin-bottom: 1.25rem; }
  .contact-language-switch[hidden], .contact-page [hidden] { display: none !important; }
  .contact-language-switch button { border: 0; border-radius: 6px; background: transparent; color: #555; padding: .4rem .85rem; font: inherit; font-size: .875rem; cursor: pointer; }
  .contact-language-switch button[aria-pressed="true"] { background: #2d3a8c; color: white; font-weight: 600; }
  .contact-language-switch button:focus-visible { outline: 2px solid #2d3a8c; outline-offset: 3px; }
  .contact-page [lang="ko"] { word-break: keep-all; overflow-wrap: anywhere; }
  .contact-page .contact-icon { margin-right: .5rem; }
  .contact-page .hiring-footer a { color: #2d3a8c; }
  .contact-page a:focus-visible, .contact-page summary:focus-visible { outline: 2px solid #2d3a8c; outline-offset: 4px; }
  .contact-page .contact-spacing { margin-top: .75rem; }
  .contact-page .contact-apply-details { margin-top: 1rem; padding-top: 1rem; border-top: 1px solid #e8eaf0; }
  .contact-page .apply-list { padding-left: 1.25rem; margin: .75rem 0 1rem; font-size: 1rem; line-height: 1.7; color: #555; }
  .contact-page .apply-list li + li { margin-top: .35rem; }
  .contact-page .mail-template { overflow-wrap: anywhere; }
  .contact-page .contact-apply .apply-action { margin-top: 1rem; }
  .contact-page .contact-apply .contact-note { margin-top: .75rem; font-size: .8125rem; }
  .contact-page .contact-apply .position-apply-btn { color: white; }
  .contact-page .contact-apply .position-apply-btn:hover { text-decoration: none; }
  .contact-page .hiring-section { margin: 2.75rem 0; font-weight: 400; }
  .contact-page .hiring-heading { font-size: 1.75rem; font-weight: 800; color: #1a1a2e; margin-bottom: .5rem; }
  .contact-page .hiring-intro { margin-bottom: 1.5rem; color: #555; }
  .contact-page .hiring-grid { display: grid; grid-template-columns: 1.15fr 1fr; gap: 1.5rem; }
  .contact-page .hiring-card { background: white; border-radius: 14px; padding: 2rem; box-shadow: 0 2px 12px rgba(0,0,0,.06); border-top: 3px solid #2d3a8c; }
  .contact-page .hiring-card h3 { color: #2d3a8c; font-size: 1.25rem; font-weight: 700; margin: 0 0 1.5rem; }
  .contact-page .hiring-topic + .hiring-topic { margin-top: 1.25rem; }
  .contact-page .hiring-topic h4 { font-size: 1rem; font-weight: 700; color: #1a1a2e; margin-bottom: .5rem; }
  .contact-page .hiring-card ul { padding-left: 1.15rem; margin: 0; color: #555; font-size: 1rem; line-height: 1.7; }
  .contact-page .hiring-card li + li { margin-top: .35rem; }
  .contact-page .hiring-background { margin-top: 1.5rem; padding-top: 1rem; border-top: 1px solid #e8eaf0; color: #555; font-size: .875rem; line-height: 1.75; }
  .contact-page .hiring-background strong { color: #2d3a8c; }
  .contact-page .hiring-footer { margin-top: 1rem; display: flex; flex-wrap: wrap; justify-content: space-between; gap: .5rem 1.5rem; font-size: .875rem; color: #666; }
  .contact-page .hiring-footer p { margin: 0; }
  .contact-page .hiring-footer a { color: #2d3a8c; }
  @media (max-width: 640px) {
    .contact-page .hiring-grid { grid-template-columns: 1fr; }
    .contact-page .hiring-card { padding: 1.5rem; }
    .contact-page .contact-grid { grid-template-columns: minmax(0, 1fr); }
  }
---

{% capture application_subject %}[PIER Lab Application] Position - Your Name{% endcapture %}
{% capture application_body %}Dear Dr. Jang,

Name:
Current affiliation / degree:
Position of interest:
Research interests and motivation:
Preferred start date and availability:
Publications, code, or project links (if applicable):

I have attached my CV / resume and academic transcripts (student applicants).

Best regards,
Your Name{% endcapture %}

{% capture application_subject_ko %}[PIER Lab 지원] 지원 분야 - 이름{% endcapture %}
{% capture application_body_ko %}장근우 박사님께,

이름:
현재 소속 / 학위:
희망 지원 분야:
연구 관심 및 지원 동기:
참여 가능한 시작일 및 기간:
논문·코드·프로젝트 링크 (해당 시):

이력서와 성적증명서(학생 지원자)를 첨부합니다.

감사합니다.
이름{% endcapture %}

<div class="contact-language-switch" role="group" aria-label="Contact language / 연락처 언어" hidden>
  <button type="button" data-language="en" lang="en" aria-pressed="true" aria-controls="contact-content-en">EN</button>
  <button type="button" data-language="ko" lang="ko" aria-pressed="false" aria-controls="contact-content-ko">한국어</button>
</div>
<div class="contact-page">
  <div id="contact-content-en" data-contact-lang="en" lang="en">

  <div class="contact-grid">
    <section class="contact-card" aria-labelledby="contact-location">
      <h3 id="contact-location"><i class="fa-solid fa-location-dot contact-icon" aria-hidden="true"></i>Location</h3>
      <p>PIER Lab (Physical Intelligence &amp; Embodied Robotics Laboratory)<br>Center for Humanoid Research, KIST<br>5 Hwarang-ro 14-gil, Seongbuk-gu<br>Seoul 02792, Republic of Korea</p>
      <p class="contact-spacing"><strong>Lab</strong> — Building L08, 4F, Room 8426<br><strong>PI Office</strong> — Building L08, 3F, Room 8310</p>
      <p class="contact-spacing" lang="ko">서울특별시 성북구 화랑로14길 5, 한국과학기술연구원</p>
      <p class="contact-spacing"><a href="https://www.google.com/maps/search/?api=1&amp;query=Korea+Institute+of+Science+and+Technology+5+Hwarang-ro+14-gil+Seoul" target="_blank" rel="noopener noreferrer">View on map <span aria-hidden="true">↗</span></a></p>
    </section>
    <section class="contact-card contact-apply" aria-labelledby="contact-pi">
      <h3 id="contact-pi"><i class="fa-solid fa-envelope contact-icon" aria-hidden="true"></i>Email &amp; How to Apply</h3>
      <p>PI: <a href="mailto:jang90@kist.re.kr">jang90@kist.re.kr</a><br>Dr. Keunwoo Jang · <span lang="ko">장근우</span></p>
      <div class="contact-apply-details">
        <p>Include your preferred position, research topic, and available start date.</p>
        <ul class="apply-list">
          <li>CV / résumé and a brief research statement</li>
          <li>Academic transcripts (student applicants)</li>
          <li>Publications, code, or project links (if applicable)</li>
        </ul>
        <p class="mail-template"><strong>Subject</strong><br>[PIER Lab Application] Position - Your Name</p>
        <p class="apply-action"><a class="position-apply-btn contact-button" href="mailto:jang90@kist.re.kr?subject={{ application_subject | strip | uri_escape }}&amp;body={{ application_body | strip | uri_escape }}"><i class="fa-regular fa-envelope contact-icon" aria-hidden="true"></i>Apply by email</a></p>
        <p class="contact-note">Opens a draft in your email app. Attach your documents before sending.</p>
      </div>
    </section>
  </div>

  <section class="hiring-section" aria-labelledby="hiring-title">
    <h2 id="hiring-title" class="hiring-heading">We're Hiring</h2>
    <p class="hiring-intro">Join us in robot learning, whole-body control, and physical interaction.<br><span style="font-size:.875rem;color:#666;">Ph.D. student positions are not currently open.</span></p>
    <div class="hiring-grid">
      <article class="hiring-card">
        <h3>Postdocs &amp; M.S. Students</h3>
        <div class="hiring-topic">
          <h4>Robot Learning</h4>
          <ul>
            <li>Visuomotor policies &amp; imitation learning</li>
            <li>Vision-Language-Action (VLA) models</li>
          </ul>
        </div>
        <div class="hiring-topic">
          <h4>Humanoids &amp; Whole-Body Control</h4>
          <ul>
            <li>Whole-body control &amp; motion planning</li>
            <li>Reinforcement learning for locomotion</li>
          </ul>
        </div>
        <div class="hiring-topic">
          <h4>Physical Interaction</h4>
          <ul>
            <li>Contact-rich manipulation &amp; force control</li>
            <li>Tactile sensing</li>
          </ul>
        </div>
        <p class="hiring-background"><strong>Background</strong><br>Postdocs: a relevant Ph.D. and robot control or learning research experience.<br>M.S. applicants: a relevant B.S., Python/C++, and eligibility for a KIST-affiliated graduate program.</p>
      </article>
      <article class="hiring-card">
        <h3>Interns &amp; Co-op Students</h3>
        <div class="hiring-topic">
          <h4>Robot Learning &amp; Data Collection</h4>
          <ul>
            <li>Teleoperation &amp; robot demonstration data</li>
            <li>Imitation learning for manipulation</li>
          </ul>
        </div>
        <div class="hiring-topic">
          <h4>Robot Systems &amp; Experiments</h4>
          <ul>
            <li>Robot control &amp; simulation</li>
            <li>Hardware integration &amp; real-robot experiments</li>
          </ul>
        </div>
        <p class="hiring-background"><strong>Background</strong><br>Engineering or computing students / recent graduates with basic Python or C++ skills.<br>Co-op applicants must be enrolled in a university field-placement program.</p>
      </article>
    </div>
    <div class="hiring-footer">
      <a href="{{ '/research/' | relative_url }}">Explore our research &amp; demonstrations <span aria-hidden="true">→</span></a>
    </div>
  </section>

  </div>
  <div id="contact-content-ko" data-contact-lang="ko" lang="ko" hidden>

  <div class="contact-grid">
    <section class="contact-card" aria-labelledby="contact-location-ko">
      <h3 id="contact-location-ko"><i class="fa-solid fa-location-dot contact-icon" aria-hidden="true"></i>위치</h3>
      <p>PIER Lab · 물리 지능 및 체화 로보틱스 연구실<br>한국과학기술연구원(KIST) 휴머노이드연구단<br>서울특별시 성북구 화랑로14길 5 (02792)</p>
      <p class="contact-spacing"><strong>연구실</strong> — L08동 4층 8426호<br><strong>연구책임자 사무실</strong> — L08동 3층 8310호</p>
      <p class="contact-spacing"><a href="https://www.google.com/maps/search/?api=1&amp;query=Korea+Institute+of+Science+and+Technology+5+Hwarang-ro+14-gil+Seoul" target="_blank" rel="noopener noreferrer">지도에서 보기 <span aria-hidden="true">↗</span></a></p>
    </section>
    <section class="contact-card contact-apply" aria-labelledby="contact-pi-ko">
      <h3 id="contact-pi-ko"><i class="fa-solid fa-envelope contact-icon" aria-hidden="true"></i>이메일 및 지원 방법</h3>
      <p>연구책임자: <a href="mailto:jang90@kist.re.kr">jang90@kist.re.kr</a><br>장근우 박사 · Keunwoo Jang</p>
      <div class="contact-apply-details">
        <p>희망 지원 분야와 연구 주제, 참여 가능한 시작일을 함께 보내주세요.</p>
        <ul class="apply-list">
          <li>이력서(CV) 및 간단한 연구 관심·지원 동기</li>
          <li>성적증명서 (학생 지원자)</li>
          <li>논문·코드·프로젝트 링크 (해당 시)</li>
        </ul>
        <p class="mail-template"><strong>메일 제목</strong><br>[PIER Lab 지원] 지원 분야 - 이름</p>
        <p class="apply-action"><a class="position-apply-btn contact-button" href="mailto:jang90@kist.re.kr?subject={{ application_subject_ko | strip | uri_escape }}&amp;body={{ application_body_ko | strip | uri_escape }}"><i class="fa-regular fa-envelope contact-icon" aria-hidden="true"></i>이메일로 지원하기</a></p>
        <p class="contact-note">메일 앱에서 작성 양식이 열립니다. 발송 전에 제출 서류를 첨부해주세요.</p>
      </div>
    </section>
  </div>

  <section class="hiring-section" aria-labelledby="hiring-title-ko">
    <h2 id="hiring-title-ko" class="hiring-heading">함께할 연구자를 모집합니다</h2>
    <p class="hiring-intro">로봇 학습, 전신 제어, 물리적 상호작용을 함께 연구할 분을 찾습니다.<br><span style="font-size:.875rem;color:#666;">현재 박사과정 학생은 모집하지 않습니다.</span></p>
    <div class="hiring-grid">
      <article class="hiring-card">
        <h3>박사후연구원 · 석사과정</h3>
        <div class="hiring-topic">
          <h4>로봇 학습</h4>
          <ul>
            <li>시각 기반 행동 정책 및 모방학습</li>
            <li>시각·언어·행동(VLA) 모델</li>
          </ul>
        </div>
        <div class="hiring-topic">
          <h4>휴머노이드 및 전신 제어</h4>
          <ul>
            <li>전신 제어 및 동작 계획</li>
            <li>강화학습 기반 보행</li>
          </ul>
        </div>
        <div class="hiring-topic">
          <h4>물리적 상호작용</h4>
          <ul>
            <li>접촉 기반 조작 및 힘 제어</li>
            <li>촉각 센싱</li>
          </ul>
        </div>
        <p class="hiring-background"><strong>지원 배경 및 요건</strong><br>박사후연구원: 관련 분야 박사학위 및 로봇 제어·학습 연구 경험<br>석사과정: 관련 분야 학사학위, Python/C++ 활용 능력 및 KIST 연계 대학원 과정 지원 자격</p>
      </article>
      <article class="hiring-card">
        <h3>연구 인턴 · 대학 현장실습생</h3>
        <div class="hiring-topic">
          <h4>로봇 학습 및 데이터 수집</h4>
          <ul>
            <li>원격조작 및 로봇 시연 데이터 수집</li>
            <li>로봇 조작을 위한 모방학습</li>
          </ul>
        </div>
        <div class="hiring-topic">
          <h4>로봇 시스템 및 실험</h4>
          <ul>
            <li>로봇 제어 및 시뮬레이션</li>
            <li>하드웨어 통합 및 실제 로봇 실험</li>
          </ul>
        </div>
        <p class="hiring-background"><strong>지원 배경 및 요건</strong><br>공학·컴퓨터 관련 전공 재학생 또는 최근 졸업자로, 기초 Python 또는 C++ 활용 능력을 갖춘 분<br>현장실습 지원자는 대학의 현장실습 프로그램에 참여할 수 있어야 합니다.</p>
      </article>
    </div>
    <div class="hiring-footer">
      <a href="{{ '/research/' | relative_url }}">연구 분야와 시연 영상 보기 <span aria-hidden="true">→</span></a>
    </div>
  </section>

  </div>
</div>

<script>
(() => {
  const root = document.querySelector('.contact-page');
  const switcher = document.querySelector('.contact-language-switch');
  const panels = root.querySelectorAll('[data-contact-lang]');
  const header = root.closest('.post').querySelector('.post-header');
  const labels = {
    en: ['Contact', 'Get in touch with the PIER Lab at KIST.'],
    ko: ['연락처', 'KIST PIER Lab의 위치와 지원 방법을 안내합니다.']
  };
  const key = 'pier-contact-language';
  const valid = value => value === 'en' || value === 'ko';
  function selectedLanguage() {
    const query = new URL(window.location.href).searchParams.get('lang');
    if (valid(query)) return query;
    try { const saved = localStorage.getItem(key); if (valid(saved)) return saved; } catch (_) {}
    return 'en';
  }
  function render(language) {
    panels.forEach(panel => { panel.hidden = panel.dataset.contactLang !== language; });
    switcher.querySelectorAll('button').forEach(button => {
      button.setAttribute('aria-pressed', String(button.dataset.language === language));
    });
    header.querySelector('.post-title').textContent = labels[language][0];
    header.querySelector('.post-description').textContent = labels[language][1];
    header.lang = language;
    document.title = labels[language][0] + ' | PIER Lab';
    const hash = window.location.hash;
    if (hash) {
      const id = hash.slice(1).replace(/-ko$/, '') + (language === 'ko' ? '-ko' : '');
      const target = document.getElementById(id);
      if (target && root.contains(target)) {
        const url = new URL(window.location.href); url.hash = id;
        history.replaceState(null, '', url);
      }
    }
  }
  switcher.addEventListener('click', event => {
    const button = event.target.closest('button[data-language]');
    if (!button) return;
    const language = button.dataset.language;
    const url = new URL(window.location.href); url.searchParams.set('lang', language);
    history.replaceState(null, '', url);
    try { localStorage.setItem(key, language); } catch (_) {}
    render(language);
  });
  render(selectedLanguage());
  switcher.hidden = false;
  window.addEventListener('popstate', () => render(selectedLanguage()));
})();
</script>

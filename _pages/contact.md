---
layout: page
title: Contact
permalink: /contact/
description: Get in touch with the PIER Lab at KIST.
nav: true
nav_order: 5
_styles: |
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

<div class="contact-page">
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

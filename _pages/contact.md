---
layout: page
title: Contact
permalink: /contact/
description: Get in touch with the PIER Lab at KIST.
nav: true
nav_order: 5
_styles: |
  .contact-page .contact-icon { margin-right: .5rem; }
  .contact-page .contact-spacing { margin-top: .75rem; }
  .contact-page .contact-apply-details { margin-top: 1rem; padding-top: 1rem; border-top: 1px solid #e8eaf0; }
  .contact-page .apply-list { padding-left: 1.25rem; margin: .75rem 0 1rem; font-size: .9375rem; line-height: 1.75; color: #555; }
  .contact-page .apply-list li + li { margin-top: .35rem; }
  .contact-page .mail-template { overflow-wrap: anywhere; }
  .contact-page .contact-apply .apply-action { margin-top: 1rem; }
  .contact-page .contact-apply .contact-note { margin-top: .75rem; font-size: .8125rem; }
  .contact-page .contact-apply .position-apply-btn { color: white; }
  .contact-page .contact-apply .position-apply-btn:hover { text-decoration: none; }
  .contact-page .hiring-section { margin: 2.75rem 0; }
  .contact-page .hiring-heading { font-size: 1.5rem; font-weight: 800; color: #1a1a2e; margin-bottom: .5rem; }
  .contact-page .hiring-intro { font-size: .9375rem; color: #555; margin-bottom: 1.5rem; }
  .contact-page .hiring-list { display: flex; flex-direction: column; gap: 1.25rem; }
  .contact-page .hiring-opening { background: white; border-radius: 16px; box-shadow: 0 2px 12px rgba(0,0,0,.06); transition: transform .3s cubic-bezier(.4,0,.2,1), box-shadow .3s cubic-bezier(.4,0,.2,1); }
  .contact-page .hiring-opening summary { position: relative; list-style: none; cursor: pointer; padding: 1.75rem 4rem 1.75rem 2rem; border-radius: 16px; }
  .contact-page .hiring-opening summary::-webkit-details-marker { display: none; }
  .contact-page .hiring-opening summary::after { content: ''; position: absolute; top: 2rem; right: 2rem; width: .5rem; height: .5rem; border-right: 2px solid #2d3a8c; border-bottom: 2px solid #2d3a8c; transform: rotate(45deg); }
  .contact-page .hiring-opening[open] summary::after { transform: rotate(225deg); top: 2.25rem; }
  .contact-page .hiring-opening h3 { color: #2d3a8c; font-size: 1.125rem; font-weight: 700; line-height: 1.5; margin: 0 0 .65rem; text-wrap: pretty; }
  .contact-page .hiring-positions { display: flex; align-items: baseline; gap: .75rem; color: #666; font-size: .8125rem; line-height: 1.6; }
  .contact-page .position-label { flex-shrink: 0; font-weight: 500; }
  .contact-page .position-options { display: flex; flex-wrap: wrap; gap: .45rem; min-width: 0; }
  .contact-page .position-option { font-weight: 400; display: inline-block; padding: .25rem .65rem; border-radius: 6px; background: #eef0ff; color: #2d3a8c; }
  @media (hover: hover) and (pointer: fine) {
    .contact-page .hiring-opening:hover { transform: translateY(-4px); box-shadow: 0 4px 20px rgba(0,0,0,.08); }
  }
  @media (prefers-reduced-motion: reduce) {
    .contact-page .hiring-opening { transition: none; }
    .contact-page .hiring-opening:hover { transform: none; }
  }
  .contact-page .hiring-preferences { margin: 0 2rem; padding: 1.25rem 0 1.75rem; border-top: 1px solid #e8eaf0; }
  .contact-page .hiring-preferences h4 { font-size: .875rem; color: #1a1a2e; font-weight: 700; margin-bottom: .75rem; }
  .contact-page .hiring-preferences ul { padding-left: 1.25rem; margin: 0; }
  .contact-page .hiring-preferences li { color: #555; font-size: .9375rem; font-weight: 400; line-height: 1.8; }
  .contact-page .hiring-preferences li + li { margin-top: .4rem; }
  .contact-page .hiring-footer { margin-top: 1.25rem; font-size: .875rem; }
  .contact-page .hiring-footer a { color: #2d3a8c; }
  .contact-page a:focus-visible, .contact-page summary:focus-visible { outline: 2px solid #2d3a8c; outline-offset: 4px; }
  @media (max-width: 640px) {
    .contact-page .contact-grid { grid-template-columns: minmax(0, 1fr); }
    .contact-page .hiring-opening summary { padding: 1.5rem 3rem 1.5rem 1.5rem; }
    .contact-page .hiring-opening summary::after { right: 1.25rem; top: 2rem; }
    .contact-page .hiring-preferences { margin: 0 1.5rem; }
    .contact-page .hiring-positions { gap: .6rem; }
  }
---

{% capture application_subject %}[PIER Lab Application] Position - Your Name{% endcapture %}

{% capture application_body %}Dear Dr. Jang,

Applications may be written in Korean or English.
한국어 또는 영어로 작성하실 수 있습니다.

Full name:
Email:
Current affiliation / university:
Department / major:
Current degree / status:
Position of interest (Postdoctoral Researcher / M.S. Student / Undergraduate Researcher — Prospective M.S.):
Intended entry semester (e.g. 2027 spring):

Research interests (select any):
- Learning-based whole-body humanoid teleoperation
- Perceptive locomotion over challenging terrain
- Tactile- and Force-based manipulation for contact-rich tasks
- Model Compression and Inference Acceleration for Vision-Language-Action (VLA) Models
Selected topic(s):

Research statement (150-300 words):
Which PIER Lab research direction interests you most and why? How does it relate to your previous experience or future research goals?

GitHub / Blog / Google Scholar links (optional):

Attachment: CV / resume (PDF, up to 10 MB, including GPA).
Academic transcripts (optional).

Best regards,
Your Name{% endcapture %}

<div class="contact-page" lang="en">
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
        <p>Applications are welcome in Korean or English. Include your affiliation, major, degree/status, preferred position, and intended entry semester.</p>
        <ul class="apply-list">
          <li><strong>CV / résumé:</strong> PDF, up to 10 MB, including GPA</li>
          <li><strong>Research statement:</strong> 150–300 words on your interests, why they matter to you, and their connection to your experience or goals</li>
          <li><strong>Optional:</strong> transcripts; GitHub, blog, or Google Scholar links</li>
        </ul>
        <p class="mail-template"><strong>Subject</strong><br>[PIER Lab Application] Position - Your Name</p>
        <p class="apply-action"><a class="position-apply-btn contact-button" href="mailto:jang90@kist.re.kr?subject={{ application_subject | strip | url_encode | replace: '+', '%20' }}&amp;body={{ application_body | strip | url_encode | replace: '+', '%20' }}"><i class="fa-regular fa-envelope contact-icon" aria-hidden="true"></i>Apply by email</a></p>
        <p class="contact-note">Opens a draft in your email app. Attach your documents before sending.</p>
      </div>
    </section>
  </div>

  <section class="hiring-section" aria-labelledby="hiring-title">
    <h2 id="hiring-title" class="hiring-heading">We're Hiring</h2>
    <p class="hiring-intro">Explore our research openings. Select a topic to view preferred qualifications.</p>
    <div class="hiring-list">
      <details class="hiring-opening">
        <summary>
          <h3>Learning-based whole-body humanoid teleoperation</h3>
          <div class="hiring-positions" aria-label="Open positions">
            <span class="position-label">Position</span>
            <div class="position-options">
              <span class="position-option">Postdoctoral Researcher</span>
              <span class="position-option">M.S. Student</span>
              <span class="position-option">Undergraduate Researcher (Prospective M.S.)</span>
            </div>
          </div>
        </summary>
        <div class="hiring-preferences">
          <h4>Preferred qualifications</h4>
          <ul>
            <li>Experience with VR teleoperation interfaces (PICO, Meta Quest)</li>
            <li>Human-to-humanoid motion retargeting and inverse kinematics</li>
            <li>RL-based motion tracking (PPO, teacher-student distillation)</li>
            <li>Sim-to-real deployment on humanoid hardware (Isaac Lab, mjlab)</li>
          </ul>
        </div>
      </details>
      <details class="hiring-opening">
        <summary>
          <h3>Perceptive locomotion over challenging terrain</h3>
          <div class="hiring-positions" aria-label="Open positions">
            <span class="position-label">Position</span>
            <div class="position-options">
              <span class="position-option">Postdoctoral Researcher</span>
              <span class="position-option">M.S. Student</span>
              <span class="position-option">Undergraduate Researcher (Prospective M.S.)</span>
            </div>
          </div>
        </summary>
        <div class="hiring-preferences">
          <h4>Preferred qualifications</h4>
          <ul>
            <li>Depth image and height map simulation with sensor noise modeling</li>
            <li>End-to-end RL locomotion policies from depth and proprioception</li>
            <li>Domain randomization and sim2sim / sim2real validation</li>
          </ul>
        </div>
      </details>
      <details class="hiring-opening">
        <summary>
          <h3>Tactile- and Force-based manipulation for contact-rich tasks</h3>
          <div class="hiring-positions" aria-label="Open positions">
            <span class="position-label">Position</span>
            <div class="position-options">
              <span class="position-option">Postdoctoral Researcher</span>
              <span class="position-option">M.S. Student</span>
              <span class="position-option">Undergraduate Researcher (Prospective M.S.)</span>
            </div>
          </div>
        </summary>
        <div class="hiring-preferences">
          <h4>Preferred qualifications</h4>
          <ul>
            <li>Fabrication and calibration of tactile sensors</li>
            <li>Embedded readout circuits and multi-sensor time synchronization</li>
            <li>Imitation learning with visuo-tactile inputs (Diffusion Policy, ACT)</li>
            <li>Real-robot deployment and evaluation on contact-rich tasks</li>
          </ul>
        </div>
      </details>
      <details class="hiring-opening">
        <summary>
          <h3>Model Compression and Inference Acceleration for Vision-Language-Action (VLA) Models</h3>
          <div class="hiring-positions" aria-label="Open positions">
            <span class="position-label">Position</span>
            <div class="position-options">
              <span class="position-option">Postdoctoral Researcher</span>
              <span class="position-option">M.S. Student</span>
              <span class="position-option">Undergraduate Researcher (Prospective M.S.)</span>
            </div>
          </div>
        </summary>
        <div class="hiring-preferences">
          <h4>Preferred qualifications</h4>
          <ul>
            <li>ONNX model export and quantization (PTQ, QAT)</li>
            <li>Inference optimization with TensorRT</li>
            <li>Experience writing custom CUDA kernels</li>
            <li>Experience training or fine-tuning VLA models</li>
          </ul>
        </div>
      </details>
    </div>
    <p class="hiring-footer"><a href="{{ '/research/' | relative_url }}">Explore our research &amp; demonstrations <span aria-hidden="true">→</span></a></p>
  </section>
</div>

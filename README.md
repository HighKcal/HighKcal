# Eungjae Kim

## About Me

숭실대학교에서 AI 소프트웨어를 전공하는 **김응재**입니다.<br>
AI가 어떤 단서로 판단을 내리고, 그 과정에서 어떤 연산을 줄일 수 있는지 궁금합니다.

논문을 읽을 때는 수식의 각 항이 왜 필요한지 제 말로 설명해 봅니다.<br>
실험 결과가 예상과 다르면 조건을 하나씩 바꿔 가며 그 이유를 찾는 걸 좋아합니다.

## Awards & Honors

<table>
  <thead>
    <tr>
      <th align="left" width="16%">Date</th>
      <th align="left" width="680">Award</th>
      <th align="left" width="15%">Project</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2026.10.09</td>
      <td>
        DevDay Exchange Community Hackathon: Seoul<br>
        Track 2 (AI for Human Life) · <strong>팀 1위</strong>
      </td>
      <td><a href="https://github.com/HighKcal/videx">VIDEX</a></td>
    </tr>
  </tbody>
</table>

## Research Interests

- **피지컬 AI** · 카메라 영상에서 행동에 필요한 단서를 추려 실시간으로 판단하는 모델
- **강화학습** · 에이전트가 행동의 가치를 과대평가하는 원인과 이를 줄이는 학습 방법
- **Transformer 아키텍처** · 어텐션 헤드별 역할과 여러 헤드의 출력을 결합하는 방식
- **언어 모델 경량화** · 저비트 양자화가 추론 품질과 속도, 메모리 사용량에 미치는 영향

## Projects

<table>
  <thead>
    <tr>
      <th align="left" width="16%">기간</th>
      <th align="left" width="24%">프로젝트</th>
      <th align="left" width="560">주요 기여 및 성과</th>
      <th align="left" width="15%">언어·기술</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">2026.11–12</td>
      <td valign="top">
        <strong><a href="https://github.com/HighKcal/ReSSUcue-Autonomous-Search-Robot">ReSSUcue</a></strong><br>
        <sub>로보틱스 프로젝트</sub><br>
        <sub>Arduino · Raspberry Pi</sub>
      </td>
      <td valign="top">
        <strong>갈림길을 기억하는 자율 탐색 로봇</strong><br>
        초음파·엔코더 기반 <a href="https://github.com/HighKcal/ReSSUcue-Autonomous-Search-Robot/blob/main/docs/navigation.md">DFS 경로 탐색</a><br>
        <a href="https://github.com/HighKcal/ReSSUcue-Autonomous-Search-Robot/blob/main/models/yolo-final/README.md">목표물 탐지</a> 연동 · <a href="https://github.com/HighKcal/ReSSUcue-Autonomous-Search-Robot/blob/main/docs/validation.md">9개 조건 모의 주행</a>
      </td>
      <td valign="top"><code>Python</code><br><code>C++</code><br>YOLO11n</td>
    </tr>
    <tr>
      <td valign="top">2026.11–12</td>
      <td valign="top">
        <strong><a href="https://github.com/HighKcal/capture-masking">가림캡처</a></strong><br>
        <sub>팀 프로젝트</sub>
      </td>
      <td valign="top">
        <strong>스크린샷 속 개인정보를 가리는 앱</strong><br>
        한국어 OCR과 이름·연락처 탐지 연동<br>
        <a href="https://github.com/HighKcal/capture-masking/blob/main/docs/collaboration.md">앱 통합</a> 및 <a href="https://github.com/HighKcal/capture-masking/releases/tag/windows-v0.1.2">Windows</a> · <a href="https://github.com/HighKcal/capture-masking/releases/tag/ubuntu-v0.1.2">Ubuntu</a> 배포
      </td>
      <td valign="top"><code>Python</code><br>RapidOCR<br>PySide6</td>
    </tr>
    <tr>
      <td valign="top">2026.10–12</td>
      <td valign="top">
        <strong><a href="https://github.com/HighKcal/PC-Resource-Monitor">PC Resource Monitor</a></strong><br>
        <sub>팀 프로젝트</sub>
      </td>
      <td valign="top">
        <strong>앱별 CPU·메모리 과다 사용 알림</strong><br>
        프로세스별 사용량 기록·비교 기능 통합<br>
        <a href="https://github.com/HighKcal/PC-Resource-Monitor/pull/7">RAM 표시 기준 통일</a> · <a href="https://github.com/HighKcal/PC-Resource-Monitor/releases/latest">Windows 배포</a>
      </td>
      <td valign="top"><code>C</code> <code>C#</code><br>WPF<br>SQLite</td>
    </tr>
    <tr>
      <td valign="top">2026.10</td>
      <td valign="top">
        <strong><a href="https://github.com/HighKcal/videx">VIDEX</a></strong><br>
        <sub>해커톤 프로젝트</sub>
      </td>
      <td valign="top">
        <strong>시각장애인을 위한 보조 앱</strong><br>
        단일 카메라로 <a href="https://github.com/kimssammwu/videx/pull/8">장애물 후보 감지</a> 구현<br>
        글자·물체 인식과 <a href="https://github.com/kimssammwu/videx/pull/9">음성 안내 통합</a>
      </td>
      <td valign="top"><code>Python</code><br>OpenCV<br>Tkinter</td>
    </tr>
    <tr>
      <td valign="top">2026.10</td>
      <td valign="top">
        <strong><a href="https://github.com/HighKcal/Learning-Without-Game-Heuristics">Learning Without<br>Game Heuristics</a></strong><br>
        <sub>강화학습 연구</sub>
      </td>
      <td valign="top">
        <strong>테트리스 블록 배치 전략 학습 실험</strong><br>
        실행 불가능한 배치의 반복 선택 분석<br>
        <a href="https://github.com/HighKcal/Learning-Without-Game-Heuristics/blob/main/docs/experiments.md">실험 기록</a>과 <a href="https://github.com/HighKcal/Learning-Without-Game-Heuristics/releases/tag/research-v1.0.0">모델 체크포인트 9개</a> 공개
      </td>
      <td valign="top"><code>Python</code><br>PyTorch<br>DDQN</td>
    </tr>
  </tbody>
</table>

## Activities

**숭실대학교 동아리 SSCC** · 2026.10<br>
팀 ‘생일파티’로 DevDay Exchange 서울 해커톤에 참가해 [VIDEX](https://github.com/kimssammwu/videx)를 개발했습니다.

## Technical Skills

- **언어** · Python, C, C#
- **AI 및 컴퓨터 비전** · PyTorch, Transformers, OpenCV, RapidOCR, ONNX Runtime
- **애플리케이션** · PySide6, WPF, SQLite, Windows API
- **개발 환경** · Git, GitHub Actions, Linux, WSL2

## Contact

[ganglim6969@gmail.com](mailto:ganglim6969@gmail.com) · [GitHub @HighKcal](https://github.com/HighKcal)

<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>과학 과목 텍스트 분류기</title>
<meta name="claude:search" content="입력한 글에서 물리, 화학, 생명과학, 지구과학 키워드를 찾아 관련 과목을 비율로 분류하고, 글자 수·단어 수·문장 수 분석 옵션을 함께 보여주는 텍스트 분석 도구입니다. 분석 옵션을 체크박스로 고르고 판단하기를 누르면 입력한 글이 표시되고 결과 카드가 나타납니다. 밝고 깔끔한 카드형 디자인이며 과목 판별기, 키워드 분석기라고도 부를 수 있습니다.">
<style>
:root {
  box-sizing: border-box;
  padding-top: env(safe-area-inset-top, 0px);
  padding-bottom: env(safe-area-inset-bottom, 0px);
  --bg: #f4f7fb;
  --text: #263449;
  --card: #ffffff;
  --shadow: #26344912;
  --sub: #7c8999;
  --border: #dce3ed;
  --border2: #e0e6ef;
  --primary: #397fca;
  --secondary-bg: #eaf0f7;
  --secondary-text: #40536a;
  --highlight-bg: #edf5ff;
  --accent: #347ac2;
  --bar-bg: #edf0f4;
  --bar-fill: #3986d8;
  --soft: #f4f7fb;
  --tags: #52647a;
  --error: #c0392b;
  --input-bg: #ffffff;
  --opt-bg: #f8fafd;
  --opt-border: #e2e8f0;
  --opt-title: #334155;
  --warn-bg: #fff4e5;
  --warn-text: #9a5b13;
  --ok-bg: #e8f7ee;
  --ok-text: #1f6f43;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    color-scheme: dark;
    --bg: #12171f;
    --text: #e3e9f2;
    --card: #1b232f;
    --shadow: #00000040;
    --sub: #93a1b5;
    --border: #33415a;
    --border2: #2c3849;
    --primary: #4a8fdc;
    --secondary-bg: #2a3647;
    --secondary-text: #cdd8e8;
    --highlight-bg: #1f2e44;
    --accent: #7db4f0;
    --bar-bg: #2c3849;
    --bar-fill: #5a9ae6;
    --soft: #222c3a;
    --tags: #a9b8cc;
    --error: #ff8a7a;
    --input-bg: #151c26;
    --opt-bg: #202a38;
    --opt-border: #33415a;
    --opt-title: #cdd8e8;
    --warn-bg: #3a2c16;
    --warn-text: #f0c27a;
    --ok-bg: #16301f;
    --ok-text: #7fd6a0;
  }
}
:root[data-theme="dark"] {
  color-scheme: dark;
  --bg: #12171f;
  --text: #e3e9f2;
  --card: #1b232f;
  --shadow: #00000040;
  --sub: #93a1b5;
  --border: #33415a;
  --border2: #2c3849;
  --primary: #4a8fdc;
  --secondary-bg: #2a3647;
  --secondary-text: #cdd8e8;
  --highlight-bg: #1f2e44;
  --accent: #7db4f0;
  --bar-bg: #2c3849;
  --bar-fill: #5a9ae6;
  --soft: #222c3a;
  --tags: #a9b8cc;
  --error: #ff8a7a;
  --input-bg: #151c26;
  --opt-bg: #202a38;
  --opt-border: #33415a;
  --opt-title: #cdd8e8;
  --warn-bg: #3a2c16;
  --warn-text: #f0c27a;
  --ok-bg: #16301f;
  --ok-text: #7fd6a0;
}
html { scroll-padding-top: env(safe-area-inset-top, 0px); }
* { box-sizing: border-box; }
body {
  margin: 0; padding: 35px 18px;
  font-family: Arial, "Malgun Gothic", "Apple SD Gothic Neo", sans-serif;
  background: var(--bg); color: var(--text);
}
.container {
  max-width: 850px; margin: auto;
  background: var(--card); padding: 32px;
  border-radius: 18px;
  box-shadow: 0 5px 25px var(--shadow);
}
h1 { font-size: 27px; margin: 6px 0 8px; }
.sub { color: var(--sub); font-size: 14px; }
.options-box {
  background: var(--opt-bg);
  border: 1px solid var(--opt-border);
  border-radius: 12px;
  padding: 16px 18px;
  margin-top: 18px;
}
.options-title { font-size: 14px; font-weight: bold; margin-bottom: 10px; color: var(--opt-title); }
.options-grid { display: flex; flex-wrap: wrap; gap: 14px 22px; }
.option-item { display: flex; align-items: center; gap: 7px; font-size: 14px; cursor: pointer; }
textarea {
  width: 100%; height: 190px; padding: 16px;
  border: 1px solid var(--border); border-radius: 10px;
  font-size: 15px; resize: vertical;
  margin: 20px 0 10px; line-height: 1.7;
  background: var(--input-bg); color: var(--text);
  font-family: inherit;
}
button {
  border: none; border-radius: 9px;
  padding: 13px 23px; font-size: 15px;
  cursor: pointer; font-weight: bold;
}
.primary { background: var(--primary); color: #fff; }
.secondary { background: var(--secondary-bg); color: var(--secondary-text); }
button:hover { opacity: .85; }
.error { color: var(--error); font-size: 14px; margin: 0 0 12px; min-height: 20px; }
.results { margin-top: 25px; }
.highlight { background: var(--highlight-bg); padding: 22px; border-radius: 12px; margin-bottom: 22px; }
.highlight h2 { color: var(--accent); margin: 8px 0; }
.grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 13px; margin: 15px 0; }
.card { border: 1px solid var(--border2); border-radius: 11px; padding: 17px; background: var(--card); }
.subject-head { display: flex; justify-content: space-between; margin-bottom: 12px; }
.bar { height: 9px; border-radius: 20px; background: var(--bar-bg); overflow: hidden; }
.fill { height: 100%; background: var(--bar-fill); }
.reason { background: var(--soft); padding: 18px; border-radius: 11px; line-height: 1.7; margin: 20px 0; }
.matched-tags { margin-top: 10px; font-size: 13px; color: var(--tags); line-height: 1.6; }
.stat-num { font-size: 22px; font-weight: bold; margin: 6px 0 4px; }
.input-text { white-space: pre-wrap; word-break: break-word; line-height: 1.7; font-size: 15px; margin-bottom: 22px; }
.hidden { display: none; }
@media (max-width: 550px) {
  .container { padding: 22px 16px; }
  .grid { grid-template-columns: 1fr; }
}
</style>
</head>
<body>
<div class="container">
  <div class="sub">SCIENCE TEXT CLASSIFIER</div>
  <h1>과학 과목 텍스트 분류기</h1>
  <p class="sub">
    과목 관련성 외에 글자 수·단어 수·문장 수 분석 옵션을 제공합니다.
  </p>

  <div class="options-box">
    <div class="options-title">포함할 분석 옵션</div>
    <div class="options-grid">
      <label class="option-item">
        <input type="checkbox" id="optCounts" checked>
        <span>글자 수 · 단어 수 · 문장 수</span>
      </label>
    </div>
  </div>

  <section id="inputArea">
    <textarea id="inputText" placeholder="분석할 글을 입력하세요."></textarea>
    <p class="error" id="errorMsg" role="alert"></p>
    <button class="primary" onclick="analyze()">판단하기</button>
  </section>

  <section id="resultArea" class="results hidden">
    <div id="output"></div>
    <button class="secondary" onclick="resetApp()">다시 하기</button>
  </section>
</div>

<script>
const keywords = {
  "물리": `변위,속도,가속도,등가속도,관성,작용,반작용,
  운동량,충격량,보존,일,에너지,운동에너지,위치에너지,
  역학적에너지,열역학,엔트로피,등적,등압,등온,단열,
  열효율,상대성이론,광속,시간팽창,길이수축,질량,
  원자모형,에너지준위,스펙트럼,에너지띠,도체,절연체,
  반도체,다이오드,옴의법칙,자기장,자기력,자성체,
  전자기유도,패러데이법칙,렌츠법칙,파동,굴절,전반사,
  광통신,전자기파,간섭,정상파,광전효과,
  비열,열량,열평형,열팽창,열전도,온도,압력,밀도,
  중력,만유인력,탄성력,마찰력,장력,수직항력,알짜힘,뉴턴,
  속력,자유낙하,포물선운동,등속운동,원운동,구심력,원심력,
  각운동량,돌림힘,충돌,일률,진동,진동수,파장,진폭,
  음파,반사,렌즈,볼록렌즈,오목렌즈,회절,도플러효과,
  전류,전압,저항,전력,전력량,전기장,전하,축전기,정전기,
  쿨롱법칙,직렬연결,병렬연결,회로,자기선속,변압기,발전기,
  초전도체,레이저,핵반응,핵분열,핵융합,방사선,쿼크,
  불확정성원리,양자역학,중력파,X선`,

  "화학": `탄소화합물,화학식량,원자량,분자량,몰,아보가드로수,
  몰부피,화학반응식,몰농도,퍼센트농도,양성자,중성자,
  전자,동위원소,평균원자량,오비탈,양자수,전자배치,
  파울리배타원리,훈트규칙,쌓음원리,주기율표,유효핵전하,
  원자반지름,이온화에너지,옥텟규칙,이온결합,공유결합,
  금속결합,전기음성도,쌍극자모멘트,극성,무극성,
  루이스전자점식,반발이론,가역반응,동적평형,
  자동이온화,이온화상수,pH,산,염기,짝산,중화반응,
  중화적정,산화,환원,산화수,활성화에너지,촉매,
  원소,원자,분자,이온,화합물,혼합물,순물질,원자번호,질량수,
  용액,용질,용매,용해도,포화,침전,기체,액체,고체,
  상태변화,증발,응고,기화,융해,끓는점,녹는점,어는점,증기압,
  보일법칙,샤를법칙,이상기체,기체상수,반응물,생성물,
  반응속도,평형상수,르샤틀리에,산성,염기성,지시약,완충용액,
  수소이온,수산화이온,산소,수소,질소,탄소,이산화탄소,
  금속,비금속,알칼리금속,할로젠,비활성기체,전이원소,
  탄화수소,알케인,알켄,알카인,에탄올,아세트산,작용기,
  구조이성질체,에스터,전지,전기분해,전극,갈바니전지,
  산화제,환원제,엔탈피,발열반응,흡열반응,반응열,헤스법칙,
  결합에너지,분자간힘,수소결합,분산력,반데르발스,
  결합각,분자구조,혼성오비탈,공명구조,
  연소,완전연소,불완전연소,연소열,연료,가연성,점화,화학반응,반응,
  발열,흡열,화학변화,물리변화,질량보존,분해반응,치환반응,
  중합,부식,가수분해,중화열`,

  "생명과학": `물질대사,항상성,바이러스,귀납법,연역법,동화,이화,
  세포호흡,ATP,효소,소화계,순환계,호흡계,배설계,
  기초대사량,뉴런,흥분전도,탈분극,도약전도,시냅스,
  근수축,중추신경계,말초신경계,교감신경,부교감신경,
  호르몬,피드백,길항작용,혈당량,삼투압,항원,항체,
  백신,혈액형,염색체,대립유전자,핵상,핵형,세포주기,
  체세포분열,감수분열,DNA,가계도,돌연변이,개체군,
  군집,천이,방형구법,물질순환,생물다양성,
  세포,세포막,세포벽,세포질,핵막,미토콘드리아,엽록체,리보솜,
  소포체,골지체,리소좀,액포,세포소기관,원핵세포,진핵세포,
  식물,동물,광합성,증산작용,기공,공변세포,뿌리,줄기,종자,
  엽록소,발효,젖산,포도당,단백질,탄수화물,지방,핵산,
  아미노산,뉴클레오타이드,유전자,유전,표현형,우성,열성,
  멘델,분리의법칙,독립의법칙,연관,교차,상염색체,성염색체,
  복제,전사,번역,RNA,mRNA,tRNA,코돈,형질,생식세포,수정,
  발생,줄기세포,분화,진화,자연선택,종분화,생태계,
  생산자,소비자,분해자,먹이사슬,먹이그물,생태피라미드,
  면역,림프구,대식세포,기억세포,병원체,감염병,
  심장,혈관,혈액,혈장,적혈구,백혈구,혈소판,콩팥,소장,
  인슐린,글루카곤,티록신,갑상샘,뇌하수체,시상하부,
  자율신경,대뇌,소뇌,연수,척수`,

  "지구과학": `대륙이동설,맨틀대류,해저확장설,고지자기,판구조론,
  발산형경계,수렴형경계,보존형경계,플룸,열점,마그마,
  화성암,퇴적암,퇴적구조,지질구조,부정합,지사학,
  상대연령,절대연령,반감기,표준화석,시상화석,지질시대,
  대멸종,고기압,저기압,기단,전선,태풍,해수,수온약층,
  대기대순환,표층해류,심층해류,용승,엘니뇨,라니냐,
  복사평형,온실효과,분광형,빈의변위법칙,광도,등급,
  HR도,주계열성,외계행성,적색편이,빅뱅우주론,
  암흑물질,암흑에너지,
  지각,맨틀,외핵,내핵,지진,지진파,진원,진앙,화산,화산활동,
  변성암,광물,암석,풍화,침식,퇴적,지층,화석,습곡,단층,절리,
  선캄브리아시대,고생대,중생대,신생대,빙하기,기후변화,
  지구온난화,대기권,대류권,성층권,중간권,열권,오존층,
  기온,기압,습도,상대습도,이슬점,구름,강수,바람,편서풍,
  무역풍,제트기류,일기도,온대저기압,열대저기압,한랭전선,
  온난전선,폐색전선,장마,황사,해류,조석,염분,밀도약층,해양,
  태양계,행성,태양,항성,은하,우리은하,성운,초신성,블랙홀,
  백색왜성,중성자별,적색거성,겉보기등급,절대등급,시차,
  연주시차,광년,허블법칙,우주팽창,우주배경복사,천구,
  일주운동,연주운동,세차운동,공전,자전,위도,경도,일식,월식,
  케플러법칙`
};

function normalizeText(str) {
  return str.replace(/\s+/g, "").toLowerCase();
}

// 1글자 키워드는 앞뒤가 한글/영문/숫자와 붙어있지 않을 때만 카운트
function countSingleCharToken(text, token) {
  const escaped = token.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
  const regex = new RegExp(`(?<![가-힣a-zA-Z0-9])${escaped}(?![가-힣a-zA-Z0-9])`, "gi");
  const matches = text.match(regex);
  return matches ? matches.length : 0;
}

function countKeyword(rawText, normText, keyword) {
  const cleanKw = keyword.trim();
  if (!cleanKw) return 0;

  const normKw = normalizeText(cleanKw);
  if (normKw.length === 1) {
    return countSingleCharToken(rawText, cleanKw);
  }

  let count = 0;
  let position = 0;
  while (true) {
    position = normText.indexOf(normKw, position);
    if (position === -1) break;
    count++;
    position += normKw.length;
  }
  return count;
}

function escapeHtml(str) {
  return str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
}

// 문장 분리 (소수점 숫자는 끊지 않음)
function splitSentences(rawText) {
  return rawText
    .split(/(?:[!?。！？]+|\.(?!\d))\s*|\n+/)
    .map(s => s.trim())
    .filter(Boolean);
}

// 글자 수, 단어 수, 문장 수 계산
function analyzeTextStats(rawText) {
  const withSpaces = rawText.length;
  const withoutSpaces = rawText.replace(/\s+/g, "").length;
  const words = rawText.trim() ? rawText.trim().split(/\s+/).length : 0;
  const sentences = splitSentences(rawText).length;
  return { withSpaces, withoutSpaces, words, sentences };
}

function analyze() {
  const rawText = document.getElementById("inputText").value;
  const errorMsg = document.getElementById("errorMsg");

  if (!rawText.trim()) {
    errorMsg.textContent = "분석할 글을 입력해주세요!";
    return;
  }
  errorMsg.textContent = "";

  const showCounts = document.getElementById("optCounts").checked;

  const normText = normalizeText(rawText);
  const scores = {};
  const matched = {};
  let total = 0;

  for (const subject in keywords) {
    scores[subject] = 0;
    matched[subject] = [];

    const words = keywords[subject]
      .split(",")
      .map(word => word.trim())
      .filter(Boolean);

    words.forEach(word => {
      const count = countKeyword(rawText, normText, word);
      scores[subject] += count;
      if (count > 0) {
        matched[subject].push(`${word}(${count})`);
      }
    });

    total += scores[subject];
  }

  const stats = analyzeTextStats(rawText);
  const inputHtml = escapeHtml(rawText);

  let html = `
    <h3>입력한 글</h3>
    <div class="card input-text">${inputHtml}</div>
  `;

  // 1. 과목 분류 결과
  if (total === 0) {
    html += `
      <div class="highlight">
        <div class="sub">분류 결과</div>
        <h2>과학 과목과 관련 없음</h2>
        <div>등록된 키워드가 발견되지 않았습니다.</div>
      </div>
    `;
  } else {
    const percentages = {};
    const subjects = Object.keys(scores);
    subjects.forEach(subject => {
      percentages[subject] = (scores[subject] / total) * 100;
    });

    const highest = Math.max(...Object.values(scores));
    const relatedSubjects = subjects.filter(
      subject => scores[subject] === highest || percentages[subject] >= 25
    );
    const primaryTitle = relatedSubjects.join(", ");

    const reasonParts = relatedSubjects.map(subject => {
      const sampleList = matched[subject].slice(0, 5).join(", ");
      return `<strong>${subject}</strong>(${percentages[subject].toFixed(1)}%): ${sampleList}`;
    });

    html += `
      <div class="highlight">
        <div class="sub">주요 관련 분야</div>
        <h2>${primaryTitle}</h2>
        <div>총 키워드 검출 횟수: ${total}회</div>
      </div>

      <h3>과목별 관련도</h3>
      <div class="grid">
    `;

    subjects.forEach(subject => {
      const percent = percentages[subject];
      const matchedText = matched[subject].length > 0
        ? `검출 키워드: ${matched[subject].join(", ")}`
        : "검출 키워드: 없음";

      html += `
        <div class="card">
          <div class="subject-head">
            <strong>${subject}</strong>
            <strong>${percent.toFixed(1)}%</strong>
          </div>
          <div class="bar"><div class="fill" style="width:${percent}%"></div></div>
          <p class="sub">검출 점수: ${scores[subject]}점</p>
          <div class="matched-tags">${matchedText}</div>
        </div>
      `;
    });

    html += `
      </div>
      <div class="reason">
        <strong>분류 근거</strong>
        <p>입력한 글에서 주요 관련 과목으로 <strong>${primaryTitle}</strong>이(가) 감지되었습니다.<br>${reasonParts.join(" / ")}</p>
      </div>
    `;
  }

  // 2. 글자 수 통계
  if (showCounts) {
    html += `
      <h3>텍스트 분량 통계</h3>
      <div class="grid">
        <div class="card">
          <div class="sub">공백 포함 글자 수</div>
          <div class="stat-num">${stats.withSpaces}자</div>
          <div class="sub">공백 제외: ${stats.withoutSpaces}자</div>
        </div>
        <div class="card">
          <div class="sub">단어 수 · 문장 수</div>
          <div class="stat-num">${stats.words}단어 / ${stats.sentences}문장</div>
          <div class="sub">문장당 평균 ${(stats.withSpaces / Math.max(1, stats.sentences)).toFixed(1)}자</div>
        </div>
      </div>
    `;
  }

  document.getElementById("output").innerHTML = html;
  showResult();
}

function showResult() {
  document.getElementById("inputArea").classList.add("hidden");
  document.getElementById("resultArea").classList.remove("hidden");
}

function resetApp() {
  document.getElementById("inputText").value = "";
  document.getElementById("errorMsg").textContent = "";
  document.getElementById("inputArea").classList.remove("hidden");
  document.getElementById("resultArea").classList.add("hidden");
}
</script>
</body>
</html>



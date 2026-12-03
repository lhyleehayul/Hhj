<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>한자 랜덤 테스트</title>
<style>
:root{font-family:system-ui,-apple-system,"Noto Sans KR",sans-serif;color:#202534;background:#f4f6fa}
*{box-sizing:border-box}body{margin:0;padding:18px}.wrap{max-width:850px;margin:auto}
header,.panel,.quiz{background:white;border:1px solid #e2e6ef;border-radius:18px;padding:20px;margin-bottom:14px}
h1{margin:0 0 6px;font-size:25px}p{color:#626b7c;line-height:1.55;margin:6px 0}
button,.filebtn{border:0;border-radius:11px;padding:11px 15px;background:#293b68;color:white;font-weight:650;cursor:pointer}
button.secondary{background:#e9edf5;color:#26334e}button.danger{background:#fff0f0;color:#a32c35}
input,textarea,select{font:inherit;border:1px solid #cfd5e1;border-radius:9px;padding:9px;width:100%;background:white}
.row{display:flex;gap:9px;flex-wrap:wrap;align-items:center}.row>*{flex:1}
.stats{display:flex;gap:10px;flex-wrap:wrap;margin-top:12px}.pill{background:#eef2fa;border-radius:20px;padding:6px 11px;font-size:13px}
#drop{border:2px dashed #aab6cc;border-radius:14px;padding:18px;text-align:center;background:#fafbfe}
#preview{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}#preview img{width:90px;height:100px;object-fit:cover;border-radius:8px;border:1px solid #ddd}
table{width:100%;border-collapse:collapse;margin-top:12px;font-size:14px}td,th{border-bottom:1px solid #e7eaf0;padding:8px;text-align:left}td input{min-width:65px}
#hanja{font-size:76px;font-family:"Noto Serif CJK KR","Batang",serif;text-align:center;padding:28px 8px 12px}
.answergrid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.answergrid label{font-size:13px;color:#626b7c}.answergrid input{margin-top:5px}
#feedback{font-weight:700;min-height:25px;margin:12px 0}
.choices{display:grid;grid-template-columns:1fr 1fr;gap:7px;margin-top:8px}
.choice{background:#edf1f8;color:#26334e;border:2px solid transparent;text-align:left;min-height:44px}
.choice.selected{border-color:#354f8b;background:#e2e9fb}
.choice:disabled{opacity:1}
.note{padding:10px 0;border-bottom:1px solid #e7eaf0}
.review-card{border:1px solid #e1e6ef;border-radius:12px;padding:12px;margin:10px 0;background:#fff}
.review-card.correct{border-left:5px solid #26965c}
.review-card.incorrect{border-left:5px solid #d34c55}
.review-status{font-weight:750;margin-bottom:6px}
.photo-shelf{display:grid;grid-template-columns:repeat(auto-fill,minmax(125px,1fr));gap:10px;margin:10px 0}
.photo-card{background:#f8f9fc;border:1px solid #dfe4ee;border-radius:12px;padding:8px;color:#26334e;text-align:left}
.photo-card img{width:100%;height:105px;object-fit:cover;border-radius:8px}.photo-card .delete-photo{margin-top:7px;width:100%;padding:7px;background:#fff0f0;color:#a32c35}
.photo-detail{border:1px solid #dfe4ee;background:#fafbfe;border-radius:14px;padding:12px;margin:12px 0}
.small{font-size:12px;color:#727b8b}.hidden{display:none!important}
body.exam-mode .wrap>header,body.exam-mode .wrap>.panel,body.exam-mode .wrap>p{display:none!important}
body.exam-mode .quiz>h2,body.exam-mode .quiz>.row,body.exam-mode #start,body.exam-mode #result{display:none!important}
body.exam-mode .quiz{max-width:650px;margin:4vh auto;padding:22px}
body.exam-mode #testarea{display:block!important}
@media(max-width:520px){body{padding:10px}.answergrid{grid-template-columns:1fr}header,.panel,.quiz{padding:15px}}
</style>
</head>
<body><div class="wrap">
<header><h1>漢字 한자 랜덤 테스트</h1><p>사진을 여러 장 올리고, 한자를 무작위로 뽑아 뜻과 음을 맞혀 보세요.</p>
<div class="stats"><span class="pill" id="count">등록 한자 0개</span><span class="pill" id="left">남은 문제 0개</span></div></header>

<section class="panel">
<h2>1. 사진 등록 및 한자 추가</h2>
<div id="drop"><b>사진을 선택하거나 여기에 끌어다 놓으세요.</b><p>여러 장을 한꺼번에 선택할 수 있고, 횟수 제한 없이 추가할 수 있어요.</p>
<input id="photos" type="file" accept="image/*" multiple></div>
<div id="preview"></div>
<div class="row" style="margin-top:10px"><button id="ocr">사진 글자 인식하기</button><button class="secondary" id="clearPhotos">사진 미리보기 지우기</button></div>
<p class="small">사진 인식은 브라우저에서 Tesseract OCR을 불러와 처리합니다. 한자→뜻→(음) 순서로 추출하고, 내장 참고 목록으로 2차 대조합니다. 전체 사전 검색은 아니며, 참고 목록에 없는 글자는 '확인 필요'로 표시됩니다. 첫 실행에는 인터넷 연결이 필요합니다.</p>
<div id="ocrstatus" class="small" aria-live="polite"></div>
<h3 style="margin:18px 0 8px">사진 보관함</h3>
<p class="small">사진을 올리면 이곳에 사진별로 보관돼요. 사진을 누르면 그 사진에 해당하는 한자만 모아 공부할 수 있어요.</p>
<div id="photoShelf" class="photo-shelf"></div>
<div id="photoDetail" class="hidden photo-detail">
  <div class="row"><b id="photoTitle">사진 학습</b><button class="secondary" id="closePhoto">보관함으로</button></div>
  <img id="activePhoto" alt="선택한 학습 사진" style="width:100%;max-height:330px;object-fit:contain;background:#f4f6fa;border-radius:12px">
  <p class="small">인식된 한자는 자동으로 아래 목록에 추가돼요. 잘못 들어온 글자는 삭제 버튼으로 제거하세요.</p>
  <p class="small">내 한자 목록</p>
  <div id="photoItems"></div>
  <div class="row"><input id="photoH" placeholder="한자"><input id="photoS" placeholder="음"><input id="photoM" placeholder="뜻"></div>
  <button id="addToPhoto" style="margin-top:8px">이 사진에 한자 추가</button>
  <button id="quizPhoto" class="secondary" style="margin-top:8px">이 사진으로 시험 보기</button>
</div>
<div class="row" style="margin-top:16px"><input id="newH" placeholder="한자 예: 學"><input id="newS" placeholder="음 예: 학"><input id="newM" placeholder="뜻 예: 배우다"></div>
<button id="add" style="margin-top:9px">한자 직접 추가</button>
<div id="entries"></div>
</section>

<section class="quiz">
<h2>2. 시험 보기</h2>
<div class="row"><label>난이도<select id="difficulty"><option value="easy">쉬움 · 한자 보고 뜻·음 객관식</option><option value="medium">중간 · 뜻·음 보고 한자 객관식</option><option value="hard">어려움 · 한자 보고 뜻·음 주관식</option></select></label><label>문제 범위<select id="range"><option value="all">전체 한자</option><option value="wrong">최근 오답만</option></select></label><label>문제 순서<select id="order"><option value="shuffle">무작위 섞기</option><option value="normal">등록 순서</option></select></label></div>
<button id="start" style="margin-top:12px">시험 시작 / 다시 섞기</button>
<div id="testarea" class="hidden">
<div class="stats"><span class="pill" id="progress">1 / 1</span><span class="pill" id="score">정답 0개</span></div>
<div id="hanja">學</div>
<div id="promptText" class="small" style="text-align:center;font-weight:700;margin-bottom:12px"></div>
<div id="easyArea" class="answergrid">
  <div><b>뜻을 선택하세요</b><div id="meaningChoices" class="choices"></div></div>
  <div><b>음을 선택하세요</b><div id="soundChoices" class="choices"></div></div>
</div>
<div id="mediumArea" class="hidden">
  <b>알맞은 한자를 선택하세요.</b><div id="hanjaChoices" class="choices"></div>
</div>
<div id="hardArea" class="hidden answergrid">
  <label>뜻<input id="typedMeaning" autocomplete="off" placeholder="뜻을 입력하세요"></label>
  <label>음<input id="typedSound" autocomplete="off" placeholder="음을 입력하세요"></label>
</div>
<div id="feedback" aria-live="polite"></div>
<div class="row"><button id="check">채점하기</button><button class="secondary" id="next">다음 문제</button></div>
<div id="reviewArea" class="hidden" style="margin-top:22px">
  <h2>이번 시험 문제 다시 보기</h2>
  <p class="small">각 문제에서 내가 고르거나 입력한 답과 정답을 비교할 수 있어요.</p>
  <div id="reviewList"></div>
  <button id="backToTop" class="secondary" style="margin-top:12px">시험 결과 맨 위로</button>
</div>
</div><div id="result" class="small"></div>
</section>
<section class="panel"><h2>3. 학습 통계</h2>
<div class="stats" id="stats"></div>
<h3>취약 한자 분석</h3><div id="weakAnalysis"></div>
<h3>최근 시험 기록</h3><div id="testHistory"></div>
<p class="small">시험별 점수와 정답률, 한자별 정답률을 자동으로 기록합니다.</p></section>
<section class="panel"><h2>4. 오답노트</h2>
<div class="row"><button id="wrongTest">오답만 다시 시험 보기</button><button class="secondary" id="clearWrong">오답 기록 초기화</button></div>
<div id="wrongNotes"></div>
</section>
<p class="small">등록한 한자 목록과 진행 기록은 이 기기의 브라우저 저장 공간에 보관됩니다. 브라우저 데이터 삭제 또는 다른 기기 사용 시 사라질 수 있으니 목록 내보내기로 백업하세요.</p>
</div>
<script>
const $=id=>document.getElementById(id);
let entries=JSON.parse(localStorage.getItem('hanjaEntries')||'null')||[
['學','학','배우다'],['愚','우','어리석다'],['而','이','말잇다'],['公','공','공평하다; 사람에 대한 공정'],
['移','이','옮기다'],['習','습','익히다'],['甘','감','달다'],['不','불','아니다'],
['說','설','말씀; 기쁘다'],['則','칙','법칙; 곧'],['恥','치','부끄럽다'],['螢','형','반딧불이'],
['益','익','다하다'],['雪','설','눈'],['當','당','마땅하다'],['是','시','이(다)']
];
let photos=[],queue=[],idx=0,score=0,wrong=[];
let selectedMeaning=null,selectedSound=null,answered=false;
let stats=JSON.parse(localStorage.getItem('hanjaStats')||'{"attempts":0,"correct":0,"byItem":{}}');
let wrongNotes=JSON.parse(localStorage.getItem('hanjaWrongNotes')||'{}');
let photoSets=JSON.parse(localStorage.getItem('hanjaPhotoSets')||'[]');
let activePhotoId=null, testStartedAt=null, activeDifficulty='easy', testRecorded=false;
let reviewAnswers=[];
let testHistory=JSON.parse(localStorage.getItem('hanjaTestHistory')||'[]');
const examMode=new URLSearchParams(location.search).get('exam')==='1';
if(examMode)document.body.classList.add('exam-mode');
function saveStats(){localStorage.setItem('hanjaStats',JSON.stringify(stats));localStorage.setItem('hanjaWrongNotes',JSON.stringify(wrongNotes));renderStats()}
function render(){
 $('count').textContent=`등록 한자 ${entries.length}개`;$('left').textContent=`남은 문제 ${queue.length?Math.max(0,queue.length-idx):0}개`;
 $('entries').innerHTML='';
 if(entries.length){
  let table=document.createElement('table');table.innerHTML='<thead><tr><th>한자</th><th>음</th><th>뜻</th><th></th></tr></thead>';
  let body=document.createElement('tbody');
  entries.forEach((e,i)=>{let tr=document.createElement('tr');tr.innerHTML=`<td><input aria-label="한자" value="${esc(e[0])}"></td><td><input aria-label="음" value="${esc(e[1])}"></td><td><input aria-label="뜻" value="${esc(e[2])}"></td><td><button class="danger">삭제</button></td>`;
   [0,1,2].forEach(j=>tr.children[j].querySelector('input').addEventListener('change',ev=>{e[j]=ev.target.value.trim();save()}));
   tr.querySelector('button').onclick=()=>{entries.splice(i,1);save()};body.append(tr)});
  table.append(body);$('entries').append(table);
  let exp=document.createElement('button');exp.textContent='목록 내보내기';exp.className='secondary';exp.style.marginTop='10px';exp.onclick=()=>{let a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify(entries,null,2)],{type:'application/json'}));a.download='한자목록.json';a.click();URL.revokeObjectURL(a.href)};$('entries').append(exp);
 }
 renderStats();renderWrong();
}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function save(){localStorage.setItem('hanjaEntries',JSON.stringify(entries));render()}
$('add').onclick=()=>{let h=$('newH').value.trim(),s=$('newS').value.trim(),m=$('newM').value.trim();if(!h||!s||!m){alert('한자, 음, 뜻을 모두 입력해 주세요.');return}entries.push([h,s,m]);$('newH').value=$('newS').value=$('newM').value='';save()};
async function normalizeImageFile(file){
 const isHeic=/\.(heic|heif)$/i.test(file.name)||/image\/hei[cf]/i.test(file.type);
 if(!isHeic)return file;
 if(!window.heic2any){
  await new Promise((ok,no)=>{let sc=document.createElement('script');sc.src='https://cdn.jsdelivr.net/npm/heic2any@0.0.4/dist/heic2any.min.js';sc.onload=ok;sc.onerror=()=>no(new Error('HEIC 변환 도구를 불러오지 못했어요.'));document.head.append(sc)});
 }
 const converted=await heic2any({blob:file,toType:'image/jpeg',quality:0.88});
 const blob=Array.isArray(converted)?converted[0]:converted;
 return new File([blob],file.name.replace(/\.(heic|heif)$/i,'.jpg'),{type:'image/jpeg',lastModified:file.lastModified});
}
$('photos').onchange=async e=>{
 const originals=Array.from(e.target.files).filter(f=>f.type.startsWith('image/')||/\.(heic|heif)$/i.test(f.name));
 if(!originals.length)return;
 $('ocrstatus').textContent='사진을 준비하고 있어요…';
 try{
  for(const original of originals){
   const f=await normalizeImageFile(original);
   photos.push(f);
   const data=await new Promise((resolve,reject)=>{let r=new FileReader();r.onload=()=>resolve(r.result);r.onerror=reject;r.readAsDataURL(f)});
   const fileKey=f.name+'|'+f.size+'|'+f.lastModified;
   photoSets.push({id:Date.now().toString(36)+Math.random().toString(36).slice(2,7),name:original.name.replace(/\.[^.]+$/,''),fileKey,data,items:[],ocrText:''});
  }
  persistPhotos();showPhotos();$('ocrstatus').textContent=`사진 ${originals.length}장을 준비했어요. 이제 '사진 글자 인식하기'를 눌러 주세요.`;
 }catch(err){
  $('ocrstatus').textContent='사진 변환 실패: '+(err.message||'이 파일 형식은 변환할 수 없어요.')+' HEIC 사진은 JPG로 변환해 다시 올려 주세요.';
 }
 e.target.value='';
};
function showPhotos(){$('preview').innerHTML='';photos.forEach(f=>{let im=document.createElement('img');im.src=URL.createObjectURL(f);im.alt=f.name;$('preview').append(im)});$('ocrstatus').textContent=`선택된 사진 ${photos.length}장`}
$('clearPhotos').onclick=()=>{photos=[];showPhotos();$('ocrstatus').textContent='사진 선택이 지워졌습니다.'};
$('drop').ondragover=e=>{e.preventDefault()};$('drop').ondrop=e=>{e.preventDefault();photos.push(...Array.from(e.dataTransfer.files).filter(f=>f.type.startsWith('image/')));showPhotos()};
$('ocr').onclick=async()=>{
 if(!photos.length){alert('먼저 사진을 선택해 주세요.');return}
 $('ocrstatus').textContent='한자 인식 엔진을 불러오는 중이에요. 첫 실행에는 언어 데이터 다운로드가 필요해요.';
 let worker=null;
 try{
  if(!window.Tesseract){
   await new Promise((ok,no)=>{
    let sc=document.createElement('script');
    sc.src='https://cdn.jsdelivr.net/npm/tesseract.js@5.1.1/dist/tesseract.min.js';
    sc.onload=ok;sc.onerror=()=>no(new Error('Tesseract 스크립트 다운로드 실패'));document.head.append(sc);
   });
  }
  const logger=m=>{
   if(m.status)$('ocrstatus').textContent='한자 인식 준비: '+m.status+(m.progress!=null?' '+Math.round(m.progress*100)+'%':'');
  };
  worker=await Tesseract.createWorker('kor+chi_tra',1,{
   logger,
   workerPath:'https://cdn.jsdelivr.net/npm/tesseract.js@5.1.1/dist/worker.min.js',
   corePath:'https://cdn.jsdelivr.net/npm/tesseract.js-core@5.1.1/tesseract-core.wasm.js',
   langPath:'https://tessdata.projectnaptha.com/4.0.0'
  });
  await worker.setParameters({preserve_interword_spaces:'1'});
  let total=0,processed=0;
  for(let i=0;i<photos.length;i++){
   const f=photos[i];
   $('ocrstatus').textContent=`사진 ${i+1}/${photos.length} 인식 중…`;
   // 다단 편집 교과서는 한 가지 페이지 분할 방식에서 글자 순서가 섞일 수 있어
   // 단일 블록·희소 텍스트·자동 레이아웃을 각각 읽고 결과를 합친다.
   let allText=[], parsedAll=[], seenChars=new Set();
   for(const mode of [Tesseract.PSM.SPARSE_TEXT,Tesseract.PSM.AUTO,Tesseract.PSM.SINGLE_BLOCK]){
    await worker.setParameters({tessedit_pageseg_mode:mode,preserve_interword_spaces:'1'});
    const result=await worker.recognize(f);
    const recognized=result.data.text||'';
    const lineText=(result.data.lines||[]).map(line=>line.text||'').filter(Boolean).join('\n');
    allText.push(recognized);
    const parsed=parseWorksheetHanja([lineText,recognized].filter(Boolean).join('\n'));
    parsed.forEach(item=>{if(!seenChars.has(item[0])){seenChars.add(item[0]);parsedAll.push(item)}});
    // 한자 자체가 잘못 읽혀도 뜻과 괄호 속 음이 정확하면 참고 사전에서
    // 유일하게 일치하는 한자를 복구한다. 사전에 없는 항목은 추측하지 않는다.
    recoverHanjaFromGloss([lineText,recognized].filter(Boolean).join('\n')).forEach(item=>{
     if(!seenChars.has(item[0])){seenChars.add(item[0]);parsedAll.push(item)}
    });
   }
   const recognized=allText.join('\n--- OCR 재시도 ---\n');
   const parsed=parsedAll;
   const key=f.name+'|'+f.size+'|'+f.lastModified;
   const set=photoSets.find(x=>x.fileKey===key);
   if(set){
    set.ocrText=recognized;
    let addedHere=0;
    parsed.forEach(item=>{
     const [ch,meaning,sound]=item;
     if(set.items.some(e=>e[0]===ch))return;
     const check=verifyWithDictionary(ch,sound,meaning);
     set.items.push([ch,sound,meaning,check.status,check.detail]);addedHere++;
     if(!entries.some(e=>e[0]===ch))entries.push([ch,sound,meaning]);
    });
    total+=addedHere;
    processed++;
   }
  }
  await worker.terminate();worker=null;
  localStorage.setItem('hanjaPhotoSets',JSON.stringify(photoSets));
  localStorage.setItem('hanjaEntries',JSON.stringify(entries));
  render();
  renderPhotoShelf();
  $('ocrstatus').textContent=total
   ? `인식 완료: ${processed}장 확인, 한자→뜻→(음) 순서로 ${total}개를 추출했어요. 사진별 목록에서 사전 2차 검증 결과도 확인해 주세요.`
   : '사진 글자는 읽었지만 한자→뜻→(음) 순서의 항목을 찾지 못했어요. OCR 원문을 확인해 괄호와 글자가 제대로 읽혔는지 살펴봐 주세요. 확인되지 않은 글자는 임의로 등록하지 않았어요.';
  if(photos.length){
   const f=photos[0],key=f.name+'|'+f.size+'|'+f.lastModified,set=photoSets.find(x=>x.fileKey===key);
   if(set)openPhoto(set.id);
  }
 }catch(err){
  if(worker){try{await worker.terminate()}catch(_){}}
  $('ocrstatus').textContent='인식 실패: '+(err&&err.message?err.message:String(err))+' / 브라우저에서 외부 OCR 파일 다운로드가 차단됐을 수 있어요. Chrome에서 다시 시도해 주세요.';
 }
};
function parseWorksheetHanja(text){
 const out=[],seen=new Set();
 const hanjaRe=/[\u3400-\u4DBF\u4E00-\u9FFF\uF900-\uFAFF]/g;
 const cleanMeaning=v=>String(v||'')
  .replace(/[＊*•·|｜]/g,' ')
  .replace(/[0-9０-９]/g,' ')
  .replace(/[.,，、。:：;；_~～]/g,' ')
  .replace(/[^가-힣\s]/g,' ')
  .replace(/\s+/g,' ').trim();
 const addFromStream=stream=>{
  const normalized=String(stream||'').replace(/[（]/g,'(').replace(/[）]/g,')');
  const matches=[...normalized.matchAll(hanjaRe)];
  for(let i=0;i<matches.length;i++){
   const hit=matches[i],h=hit[0],begin=hit.index+1;
   const end=i+1<matches.length?matches[i+1].index:normalized.length;
   const segment=normalized.slice(begin,end);
   // 해당 한자 뒤쪽에서 가장 가까운 괄호 음을 찾는다. 다음 한자 전까지만
   // 조사하므로 옆 항목의 뜻·음을 잘못 연결하는 일을 줄인다.
   const soundMatch=segment.match(/[（(]\s*([가-힣])\s*[）)]/);
   if(!soundMatch)continue;
   const rawMeaning=segment.slice(0,soundMatch.index);
   const meaning=cleanMeaning(rawMeaning);
   const sound=soundMatch[1];
   if(!meaning||meaning.length>20||seen.has(h))continue;
   // 페이지 번호와 단원 제목 등은 뜻으로 등록하지 않는다.
   if(/^(신습한자|함께성장하는|오늘의행사|오늘의학습)$/.test(meaning.replace(/\s/g,'')))continue;
   // 뜻은 최소 한 글자 이상의 한글이어야 하며, 숫자·기호만 있는 후보는 제외한다.
   if(!/[가-힣]/.test(meaning))continue;
   seen.add(h);out.push([h,meaning,sound]);
  }
 };
 // OCR 줄별로 먼저 검사한 뒤 전체 텍스트를 검사한다. 중복 한자는 한 번만 남긴다.
 const lines=String(text||'').split(/\r?\n/).map(v=>v.trim()).filter(Boolean);
 for(const line of lines)addFromStream(line);
 addFromStream(lines.join(' '));
 return out;
}
function recoverHanjaFromGloss(text){
 const out=[],seen=new Set();
 const normalized=String(text||'').replace(/[（]/g,'(').replace(/[）]/g,')');
 const re=/([가-힣][가-힣\s,，、·ㆍ]{0,18})\s*\(\s*([가-힣])\s*\)/g;
 for(const m of normalized.matchAll(re)){
  const gloss=m[1].replace(/[,，、·ㆍ]/g,' ').replace(/\s+/g,' ').trim();
  const sound=m[2];
  const key=norm(gloss);
  const matches=Object.entries(HANJA_REFERENCE).filter(([h,r])=>r.sound===sound&&r.meanings.some(v=>norm(v)===key));
  if(matches.length===1&&!seen.has(matches[0][0])){seen.add(matches[0][0]);out.push([matches[0][0],gloss,sound]);}
 }
 return out;
}
function norm(v){return String(v||'').toLowerCase().replace(/\s/g,'').replace(/[.,，、。]/g,'')}
function optionsFor(kind,correct){
 let vals=[correct];
 let pool=[...new Set(entries.map(e=>e[kind]).filter(v=>v&&v!==correct))];
 pool.sort(()=>Math.random()-.5);
 vals.push(...pool.slice(0,3));
 while(vals.length<4) vals.push(kind===1?'다른 음'+(vals.length+1):'다른 뜻'+(vals.length+1));
 return vals.sort(()=>Math.random()-.5);
}
function drawChoices(id,vals,selectedSetter){
 let root=$(id);root.innerHTML='';
 vals.forEach(v=>{let b=document.createElement('button');b.className='choice';b.textContent=v;b.onclick=()=>{if(answered)return;[...root.children].forEach(x=>x.classList.remove('selected'));b.classList.add('selected');selectedSetter(v)};root.append(b)});
}
function persistPhotos(){localStorage.setItem('hanjaPhotoSets',JSON.stringify(photoSets));renderPhotoShelf()}
function renderPhotoShelf(){
 let root=$('photoShelf');if(!root)return;root.innerHTML='';
 if(!photoSets.length){root.innerHTML='<p class="small">아직 보관된 사진이 없어요. 위에서 사진을 추가해 주세요.</p>';return}
 photoSets.forEach((set,i)=>{
  let card=document.createElement('div');card.className='photo-card';
  let open=document.createElement('button');open.className='photo-card';open.style.width='100%';
  open.innerHTML=`<img src="${set.data}" alt=""><b>${esc(set.name||'학습 사진 '+(i+1))}</b><div class="small">등록 한자 ${set.items.length}개</div>`;
  open.onclick=()=>openPhoto(set.id);
  let del=document.createElement('button');del.className='delete-photo';del.textContent='사진 삭제';del.onclick=()=>{
   if(!confirm('이 사진과 사진에 연결된 한자 목록을 삭제할까요?'))return;
   photoSets=photoSets.filter(x=>x.id!==set.id);
   if(activePhotoId===set.id){activePhotoId=null;$('photoDetail').classList.add('hidden')}
   persistPhotos();
  };
  card.append(open,del);root.append(card);
 });
}
function openPhoto(id){
 activePhotoId=id;let set=photoSets.find(x=>x.id===id);if(!set)return;
 $('photoDetail').classList.remove('hidden');$('activePhoto').src=set.data;$('photoTitle').textContent=set.name;
 renderPhotoItems();$('photoDetail').scrollIntoView({behavior:'smooth',block:'start'});
}
const HANJA_GLOSSARY={
 '學':['학','배우다'],'愚':['우','어리석다'],'而':['이','말잇다'],'公':['공','공평하다'],
 '移':['이','옮기다'],'習':['습','익히다'],'甘':['감','달다'],'不':['불','아니다'],
 '說':['설','말씀, 기쁘다'],'則':['칙','법칙, 곧'],'恥':['치','부끄럽다'],
 '螢':['형','반딧불이'],'當':['당','마땅하다'],'盡':['진','다하다'],'雪':['설','눈'],'是':['시','이다']
};
// Offline reference dictionary for second-pass verification.
// Meanings include common textbook glosses; unlisted characters are marked "사전 확인 필요".
const HANJA_REFERENCE={
 '矛':{sound:'모',meanings:['창']},
 '利':{sound:'리',meanings:['이롭다']},
 '尾':{sound:'미',meanings:['꼬리']},
 '盾':{sound:'순',meanings:['방패']},
 '朝':{sound:'조',meanings:['아침']},
 '生':{sound:'생',meanings:['나다','살다']},
 '蛇':{sound:'사',meanings:['뱀']},
 '三':{sound:'삼',meanings:['셋','삼']},
 '信':{sound:'신',meanings:['믿다']},
 '漁':{sound:'어',meanings:['고기잡다','고기 잡다']},
 '暮':{sound:'모',meanings:['저물다']},
 '夫':{sound:'부',meanings:['남편','사내']},
 '四':{sound:'사',meanings:['넷']},
 '學':{sound:'학',meanings:['배우다']},
 '愚':{sound:'우',meanings:['어리석다']},
 '而':{sound:'이',meanings:['말잇다','말 잇다']},
 '公':{sound:'공',meanings:['공평하다']},
 '移':{sound:'이',meanings:['옮기다']},
 '習':{sound:'습',meanings:['익히다']},
 '甘':{sound:'감',meanings:['달다']},
 '不':{sound:'불',meanings:['아니다']},
 '說':{sound:'설',meanings:['말씀','기쁘다']},
 '則':{sound:'칙',meanings:['법칙','곧']},
 '恥':{sound:'치',meanings:['부끄럽다']},
 '螢':{sound:'형',meanings:['반딧불이']},
 '益':{sound:'익',meanings:['이롭다','더하다']},
 '盡':{sound:'진',meanings:['다하다']},
 '雪':{sound:'설',meanings:['눈']},
 '當':{sound:'당',meanings:['마땅하다']},
 '是':{sound:'시',meanings:['이다','이']},
 '雨':{sound:'우',meanings:['비']},
 '木':{sound:'목',meanings:['나무']},
 '水':{sound:'수',meanings:['물']},
 '火':{sound:'화',meanings:['불']},
 '山':{sound:'산',meanings:['메','산']},
 '日':{sound:'일',meanings:['날','해']},
 '月':{sound:'월',meanings:['달']},
 '人':{sound:'인',meanings:['사람']},
 '口':{sound:'구',meanings:['입']},
 '大':{sound:'대',meanings:['크다']},
 '小':{sound:'소',meanings:['작다']}
};
function verifyWithDictionary(h,sound,meaning){
 const ref=HANJA_REFERENCE[h];
 if(!ref)return {status:'확인 필요',detail:'내장 참고 목록에 없는 한자'};
 const sameSound=norm(ref.sound)===norm(sound);
 const normalizedMeaning=norm(meaning);
 const sameMeaning=ref.meanings.some(v=>normalizedMeaning===norm(v)||normalizedMeaning.includes(norm(v)));
 if(sameSound&&sameMeaning)return {status:'사전 일치',detail:'한자·음·뜻이 참고 사전과 일치'};
 if(!sameSound&&!sameMeaning)return {status:'불일치',detail:`사전: ${ref.meanings.join(' / ')} · ${ref.sound}`};
 if(!sameSound)return {status:'음 확인 필요',detail:`사전 음: ${ref.sound}`};
 return {status:'뜻 확인 필요',detail:`사전 뜻: ${ref.meanings.join(' / ')}`};
}
function renderPhotoItems(){
 let set=photoSets.find(x=>x.id===activePhotoId);if(!set)return;
 let root=$('photoItems');root.innerHTML='';
 if(!set.items.length){root.innerHTML='<p class="small">아직 인식된 한자가 없어요. 사진 글자 인식하기를 눌러 주세요.</p>';return}
 let t=document.createElement('table');t.innerHTML='<tr><th>한자</th><th>음</th><th>뜻</th><th></th></tr>';
 set.items.forEach((e,i)=>{
  let tr=document.createElement('tr');
  tr.innerHTML=`<td><input aria-label="한자 수정" value="${esc(e[0])}" style="width:58px"></td><td><input aria-label="음 입력" value="${esc(e[1])}" placeholder="음"></td><td><input aria-label="뜻 입력" value="${esc(e[2])}" placeholder="뜻"></td><td><button class="danger">삭제</button></td>`;
  [0,1,2].forEach(j=>tr.children[j].querySelector('input').addEventListener('change',ev=>{
   set.items[i][j]=ev.target.value.trim();
   const check=verifyWithDictionary(set.items[i][0],set.items[i][1],set.items[i][2]);
   set.items[i][3]=check.status;set.items[i][4]=check.detail;
   localStorage.setItem('hanjaPhotoSets',JSON.stringify(photoSets));
   renderPhotoItems();
   renderPhotoShelf();
  }));
  tr.querySelector('button').onclick=()=>{set.items.splice(i,1);persistPhotos();renderPhotoItems()};
  t.append(tr);
  if(e[3]){
   let statusRow=document.createElement('tr');
   let statusCell=document.createElement('td');statusCell.colSpan=4;
   statusCell.className='small';
   statusCell.textContent='사전 2차 검증: '+e[3]+(e[4]?' · '+e[4]:'');
   statusCell.style.color=e[3]==='사전 일치'?'#16804a':(e[3]==='불일치'?'#b33a42':'#8a6417');
   statusRow.append(statusCell);t.append(statusRow);
  }
 });
 root.append(t);
 let complete=set.items.filter(e=>e[0]&&e[1]&&e[2]).length;
 let note=document.createElement('p');note.className='small';note.textContent=`시험에 사용할 수 있는 한자: ${complete} / ${set.items.length}개 (음과 뜻을 모두 입력한 항목만 출제돼요.)`;root.append(note);
 if(set.ocrText){
  let details=document.createElement('details');details.style.marginTop='10px';
  let summary=document.createElement('summary');summary.textContent='인식된 원문 확인';details.append(summary);
  let pre=document.createElement('pre');pre.style.whiteSpace='pre-wrap';pre.style.fontSize='12px';pre.textContent=set.ocrText;details.append(pre);root.append(details);
 }
}
function renderStats(){
 if(!$('stats'))return;
 let pct=stats.attempts?Math.round(stats.correct/stats.attempts*100):0;
 $('stats').innerHTML=`<span class="pill">총 풀이 ${stats.attempts}회</span><span class="pill">정답 ${stats.correct}회</span><span class="pill">정답률 ${pct}%</span><span class="pill">오답 한자 ${Object.keys(wrongNotes).length}개</span>`;
 let weak=$('weakAnalysis'),hist=$('testHistory');
 if(weak){let rows=Object.entries(stats.byItem||{}).map(([k,v])=>({k,...v,p:v.attempts?Math.round(v.correct/v.attempts*100):0})).sort((a,b)=>a.p-b.p);
  weak.innerHTML=rows.length?rows.slice(0,8).map(x=>`<div class="note"><b>${esc(x.k)}</b>　정답률 ${x.p}% <span class="small">(${x.correct}/${x.attempts})</span></div>`).join(''):'<p class="small">아직 분석할 기록이 없습니다.</p>';}
 if(hist){hist.innerHTML=testHistory.length?testHistory.slice(0,10).map(x=>`<div class="note">${esc(x.date)} · ${x.score}/${x.total}개 정답 · ${x.rate}%</div>`).join(''):'<p class="small">아직 완료한 시험이 없습니다.</p>';}
}
function renderWrong(){
 if(!$('wrongNotes'))return;
 let root=$('wrongNotes');root.innerHTML='';
 let keys=Object.keys(wrongNotes);
 if(!keys.length){root.innerHTML='<p class="small">아직 오답이 없습니다. 시험을 풀면 여기에 자동으로 쌓입니다.</p>';return}
 keys.forEach(k=>{let n=wrongNotes[k],e=entries.find(x=>x[0]===k);let d=document.createElement('div');d.className='note';
 d.innerHTML=`<b style="font-size:25px">${esc(k)}</b>　${esc(n.sound||e?.[1]||'')} · ${esc(n.meaning||e?.[2]||'')}<div class="small">오답 ${n.misses||0}회 · 최근 기록: ${esc(n.last||'')}</div>`;
 root.append(d)});
}
function begin(src){
 if(!src.length){alert('시험 볼 한자가 없습니다. 먼저 한자를 등록해 주세요.');return}
 if($('order').value==='shuffle')src.sort(()=>Math.random()-.5);
 const difficulty=$('difficulty').value;
 if(!examMode){
  localStorage.setItem('hanjaExamSession',JSON.stringify({src,difficulty,created:Date.now()}));
  const url=location.href.split('?')[0]+'?exam=1';
  const win=window.open(url,'hanjaExamWindow');
  if(!win){alert('새 창이 차단됐어요. 브라우저 설정에서 팝업을 허용해 주세요.');return}
  return;
 }
 queue=src;idx=0;score=0;wrong=[];testStartedAt=new Date();testRecorded=false;
 activeDifficulty=difficulty;
 $('result').textContent='';$('testarea').classList.remove('hidden');showQuestion();
}
$('start').onclick=()=>{
 let src=entries.map((e,i)=>({e,i}));
 if($('range').value==='wrong')src=src.filter(x=>wrongNotes[x.e[0]]);
 begin(src);
};
$('wrongTest').onclick=()=>begin(entries.map((e,i)=>({e,i})).filter(x=>wrongNotes[x.e[0]]));
function finishTest(){
 if(testRecorded)return;testRecorded=true;
 let total=queue.length,rate=total?Math.round(score/total*100):0;
 testHistory.unshift({date:new Date().toLocaleString('ko-KR'),score,total,rate,difficulty:activeDifficulty});
 testHistory=testHistory.slice(0,30);localStorage.setItem('hanjaTestHistory',JSON.stringify(testHistory));
 renderStats();
}
function showQuestion(){
 selectedMeaning=selectedSound=null;answered=false;
 $('easyArea').classList.toggle('hidden',activeDifficulty!=='easy');
 $('mediumArea').classList.toggle('hidden',activeDifficulty!=='medium');
 $('hardArea').classList.toggle('hidden',activeDifficulty!=='hard');
 if(idx>=queue.length){
  $('hanja').textContent='완료!';$('promptText').textContent='';
  $('meaningChoices').innerHTML=$('soundChoices').innerHTML=$('hanjaChoices').innerHTML='';
  $('feedback').textContent=`시험 종료 · ${queue.length}문제 중 ${score}개 정답`;
  $('progress').textContent=`${queue.length} / ${queue.length}`;$('left').textContent='남은 문제 0개';
  finishTest();renderStats();renderWrong();renderReview();
  $('reviewArea').classList.remove('hidden');
  $('check').classList.add('hidden');$('next').classList.add('hidden');
  return
 }
 let e=queue[idx].e;
 $('hanja').textContent=activeDifficulty==='medium'?'뜻과 음을 보고 한자를 고르세요':e[0];
 $('promptText').textContent=activeDifficulty==='medium'?`${e[2]} · ${e[1]}`:'';
 $('feedback').textContent='';
 $('progress').textContent=`${idx+1} / ${queue.length}`;$('score').textContent=`이번 시험 정답 ${score}개`;
 if(activeDifficulty==='easy'){
  drawChoices('meaningChoices',optionsFor(2,e[2]),v=>selectedMeaning=v);
  drawChoices('soundChoices',optionsFor(1,e[1]),v=>selectedSound=v);
 }else if(activeDifficulty==='medium'){
  let vals=[e[0],...queue.map(x=>x.e[0]).filter(v=>v!==e[0])].filter((v,i,a)=>a.indexOf(v)===i).sort(()=>Math.random()-.5).slice(0,4);
  while(vals.length<4)vals.push(['山','水','木','火','口','日'][vals.length]);
  drawChoices('hanjaChoices',vals,v=>selectedMeaning=v);
 }else{$('typedMeaning').value='';$('typedSound').value=''}
 $('left').textContent=`남은 문제 ${queue.length-idx}개`;
}
function renderReview(){
 let root=$('reviewList');root.innerHTML='';
 reviewAnswers.forEach((a,i)=>{
  let card=document.createElement('div');
  card.className='review-card '+(a.correct?'correct':'incorrect');
  let status=a.correct?'✓ 정답':'✕ 오답';
  card.innerHTML=`<div class="review-status">${status} · ${i+1}번 문제</div>
  <div style="font-size:27px;font-weight:700;margin:4px 0">${esc(a.hanja)}</div>
    <div>내 답: ${esc(a.userAnswer)}</div>
    <div>정답: ${esc(a.meaning)} · ${esc(a.sound)}</div>`;
  root.append(card);
 });
}
$('backToTop').onclick=()=>window.scrollTo({top:0,behavior:'smooth'});
$('check').onclick=()=>{
 if(!queue.length||idx>=queue.length||answered)return;
 let e=queue[idx].e,key=e[0],ok=false,details='';
 if(activeDifficulty==='easy'){
  if(selectedMeaning===null||selectedSound===null){$('feedback').textContent='뜻과 음을 각각 하나씩 선택해 주세요.';return}
  let okM=norm(selectedMeaning)===norm(e[2]),okS=norm(selectedSound)===norm(e[1]);ok=okM&&okS;
 }else if(activeDifficulty==='medium'){
  if(selectedMeaning===null){$('feedback').textContent='한자를 하나 선택해 주세요.';return}
  ok=selectedMeaning===e[0];
 }else{
  let m=norm($('typedMeaning').value),snd=norm($('typedSound').value);
  if(!m||!snd){$('feedback').textContent='뜻과 음을 모두 입력해 주세요.';return}
  ok=m===norm(e[2])&&snd===norm(e[1]);
 }
 answered=true;
 let userAnswer='';
 if(activeDifficulty==='easy') userAnswer=`뜻: ${selectedMeaning} / 음: ${selectedSound}`;
 else if(activeDifficulty==='medium') userAnswer=`선택한 한자: ${selectedMeaning}`;
 else userAnswer=`뜻: ${$('typedMeaning').value.trim()} / 음: ${$('typedSound').value.trim()}`;
 reviewAnswers.push({hanja:e[0],meaning:e[2],sound:e[1],userAnswer,correct:ok,difficulty:activeDifficulty});
 stats.attempts++;stats.byItem[key]=stats.byItem[key]||{attempts:0,correct:0};stats.byItem[key].attempts++;
 if(ok){score++;stats.correct++;stats.byItem[key].correct++;$('feedback').textContent='정답!'}
 else{
  wrong.push(queue[idx].i);
  wrongNotes[key]=wrongNotes[key]||{sound:e[1],meaning:e[2],misses:0};
  wrongNotes[key].sound=e[1];wrongNotes[key].meaning=e[2];wrongNotes[key].misses++;wrongNotes[key].last=new Date().toLocaleDateString('ko-KR');
  $('feedback').textContent=`오답 · 정답은 ${e[0]} (${e[2]}, ${e[1]})`;
 }
 [...$('meaningChoices').children,...$('soundChoices').children,...$('hanjaChoices').children].forEach(b=>b.disabled=true);
 $('score').textContent=`이번 시험 정답 ${score}개`;saveStats();renderWrong();
};
$('next').onclick=()=>{if(idx<queue.length)idx++;showQuestion()};
$('clearWrong').onclick=()=>{if(confirm('오답노트의 기록을 모두 지울까요?')){wrongNotes={};saveStats();renderWrong()}};
$('closePhoto').onclick=()=>{$('photoDetail').classList.add('hidden');activePhotoId=null};
$('addToPhoto').onclick=()=>{
 let set=photoSets.find(x=>x.id===activePhotoId);if(!set)return;
 let h=$('photoH').value.trim(),s=$('photoS').value.trim(),m=$('photoM').value.trim();
 if(!h||!s||!m){alert('한자, 음, 뜻을 모두 입력해 주세요.');return}
 set.items.push([h,s,m]);$('photoH').value=$('photoS').value=$('photoM').value='';
 persistPhotos();renderPhotoItems();
};
$('quizPhoto').onclick=()=>{
 let set=photoSets.find(x=>x.id===activePhotoId);if(!set||!set.items.some(e=>e[0]&&e[1]&&e[2])){alert('이 사진의 한자에 음과 뜻을 먼저 입력해 주세요.');return}
 begin(set.items.map((e,i)=>({e,i})).filter(x=>x.e[0]&&x.e[1]&&x.e[2]));
};
if(examMode){
 const saved=JSON.parse(localStorage.getItem('hanjaExamSession')||'null');
 if(saved&&Array.isArray(saved.src)&&saved.src.length){
  activeDifficulty=saved.difficulty||'easy';queue=saved.src;idx=0;score=0;wrong=[];reviewAnswers=[];testStartedAt=new Date();testRecorded=false;
  $('reviewArea').classList.add('hidden');$('check').classList.remove('hidden');$('next').classList.remove('hidden');
  $('testarea').classList.remove('hidden');showQuestion();
 }else{$('testarea').classList.remove('hidden');$('hanja').textContent='시험 정보가 없어요.';$('feedback').textContent='원래 창에서 시험을 다시 시작해 주세요.'}
}else{renderPhotoShelf();render();}
window.addEventListener('storage',e=>{if(['hanjaStats','hanjaWrongNotes','hanjaTestHistory'].includes(e.key)){stats=JSON.parse(localStorage.getItem('hanjaStats')||'{"attempts":0,"correct":0,"byItem":{}}');wrongNotes=JSON.parse(localStorage.getItem('hanjaWrongNotes')||'{}');testHistory=JSON.parse(localStorage.getItem('hanjaTestHistory')||'[]');renderStats();renderWrong();}});
</script></body></html>

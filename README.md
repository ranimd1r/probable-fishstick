<!DOCTYPE html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>SHIFT AI — Raduga KDR</title>
<style>
:root{--bg:#0b1220;--bg2:#111a2e;--card:#16213a;--line:#25335533;--tx:#e6edf8;--mu:#8fa0bf;--ac:#38bdf8;--ac2:#2563eb;--ok:#22c55e;--wr:#f59e0b;--er:#ef4444}
*{box-sizing:border-box}body{margin:0;font-family:Segoe UI,system-ui,sans-serif;background:radial-gradient(1200px 600px at 80% -10%,#15305c55,transparent),var(--bg);color:var(--tx);min-height:100vh}
header{display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between;padding:14px 22px;background:#0b1220ee;border-bottom:1px solid #2a3b60;position:sticky;top:0;z-index:5;backdrop-filter:blur(8px)}
.logo{font-weight:800;font-size:20px;letter-spacing:.5px}.logo b{color:var(--ac)}.logo small{display:block;font-size:11px;color:var(--mu);font-weight:400}
nav{display:flex;gap:6px;flex-wrap:wrap}nav button,.btn{background:var(--card);color:var(--tx);border:1px solid #2a3b60;padding:9px 15px;border-radius:9px;cursor:pointer;font-size:14px;transition:.2s}
nav button:hover,.btn:hover{border-color:var(--ac);transform:translateY(-1px)}nav button.on,.btn.pr{background:linear-gradient(135deg,var(--ac2),var(--ac));border-color:transparent;color:#fff}
.btn.dg{border-color:#7f1d1d;color:#fca5a5}.right{display:flex;gap:8px;align-items:center}
main{padding:22px;max-width:1200px;margin:auto;animation:fade .4s}@keyframes fade{from{opacity:0;transform:translateY(8px)}to{opacity:1}}
h2{margin:0 0 4px}.sub{color:var(--mu);margin:0 0 18px;font-size:14px}
.grid{display:grid;gap:14px;grid-template-columns:repeat(auto-fit,minmax(210px,1fr))}.g2{grid-template-columns:repeat(auto-fit,minmax(320px,1fr));margin-top:14px}
.card{background:linear-gradient(160deg,var(--card),var(--bg2));border:1px solid #2a3b60;border-radius:14px;padding:16px}
.k{color:var(--mu);font-size:13px}.v{font-size:30px;font-weight:700;margin-top:4px}.ok{color:var(--ok)}.wr{color:var(--wr)}.er{color:var(--er)}.ac{color:var(--ac)}
.bar{height:10px;background:#0b1428;border-radius:6px;overflow:hidden;margin:6px 0 12px}.bar i{display:block;height:100%;border-radius:6px;transition:width 1s}
table{width:100%;border-collapse:collapse;font-size:14px}th,td{padding:10px 8px;text-align:left;border-bottom:1px solid #25335577;vertical-align:top}th{color:var(--mu);font-weight:600}
.tw{overflow-x:auto}.tag{display:inline-block;padding:3px 10px;border-radius:20px;font-size:12px;background:#1e3a8a55;border:1px solid #3b82f6}
.tag.equipment{background:#7f1d1d55;border-color:var(--er)}.tag.material{background:#78350f55;border-color:var(--wr)}.tag.changeover{background:#14532d55;border-color:var(--ok)}
select,input,textarea{background:#0b1428;color:var(--tx);border:1px solid #2a3b60;border-radius:8px;padding:9px;font:inherit;width:100%}textarea{min-height:70px}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:end;margin-bottom:12px}.row>*{flex:1;min-width:140px}.row .btn{flex:0 0 auto}
.box{padding:12px;border-radius:10px;background:#0b1428;border:1px solid #2a3b60;margin:10px 0;font-size:14px;line-height:1.5}.box.w{border-color:var(--er);background:#7f1d1d33}
#toast{position:fixed;right:18px;bottom:18px;display:flex;flex-direction:column;gap:8px;z-index:20}.t{background:#14532d;border:1px solid var(--ok);padding:11px 16px;border-radius:10px;animation:fade .3s}.t.e{background:#7f1d1d;border-color:var(--er)}
#modal{position:fixed;inset:0;background:#000a;display:none;align-items:center;justify-content:center;z-index:15;padding:14px}#modal.on{display:flex}#modal .card{max-width:560px;width:100%;max-height:90vh;overflow:auto}
.tl{position:relative;height:34px;background:#0b1428;border-radius:8px;margin:8px 0}.tl i{position:absolute;top:0;height:100%;border-radius:6px;opacity:.9}
.note{font-size:12px;color:var(--mu);margin-top:18px}
@media print{header,#toast,.noprint{display:none!important}body{background:#fff;color:#000}.card{background:#fff;border-color:#999;color:#000}.k,.sub,th{color:#333}}
@media(max-width:600px){main{padding:12px}.v{font-size:24px}}
</style></head><body>
<header><div class="logo">SHIFT <b>AI</b><small>Raduga KDR · TPA-01 · S01</small></div><nav id="nav"></nav>
<div class="right"><button class="btn" id="lg"></button></div></header>
<main id="m"></main><div id="toast"></div><div id="modal"><div class="card" id="mb"></div></div>
<script>
const PLAN=1500,SHIFT=480,PLANNED=450,KEY="shiftai_v1";
const T={
dash:["Главная панель","Басты тақта"],down:["Остановки","Тоқтаулар"],ai:["AI Analyzer","AI талдағыш"],rep:["Отчёты","Есептер"],
sub:["Смена S01 · 08:00–16:00 · оборудование TPA-01","S01 ауысымы · 08:00–16:00 · TPA-01 жабдығы"],
plan:["План","Жоспар"],fact:["Годных изделий","Жарамды өнім"],lack:["Недовыпуск","Жетіспеушілік"],oee:["OEE","OEE"],
av:["Доступность","Қолжетімділік"],pf:["Производительность","Өнімділік"],ql:["Качество","Сапа"],dt:["Простои всего","Жалпы тоқтау"],
min:["мин","мин"],pcs:["шт.","дана"],tl:["Смена 08:00–16:00: остановки","Ауысым 08:00–16:00: тоқтаулар"],
cmp:["Выполнение плана","Жоспардың орындалуы"],comp:["Компоненты OEE","OEE құрамы"],
st:["Начало","Басы"],en:["Конец","Соңы"],du:["Длительность","Ұзақтығы"],ms:["Сообщение оборудования","Жабдық хабары"],
co:["Комментарий оператора","Оператор пікірі"],ct:["Категория","Санат"],all:["Все категории","Барлық санаттар"],
det:["Подробнее","Толығырақ"],add:["Добавить остановку","Тоқтау қосу"],addb:["Добавить","Қосу"],close:["Закрыть","Жабу"],save:["Сохранить","Сақтау"],
sel:["Выберите остановку","Тоқтауды таңдаңыз"],run:["Анализировать","Талдау"],
demo:["Локальный демонстрационный анализатор (правила на JavaScript). Это не нейросеть.","Жергілікті демо-талдағыш (JavaScript ережелері). Бұл нейрожелі емес."],
cause:["Предполагаемая причина","Ықтимал себеп"],why:["Почему такой вывод","Неліктен осындай қорытынды"],rec:["Рекомендация","Ұсыныс"],
conf:["Подтвердить категорию","Санатты растау"],chg:["Изменить категорию","Санатты өзгерту"],mc:["Комментарий мастера","Шебердің пікірі"],
mis:["⚠ Несоответствие: сообщение оборудования и комментарий оператора указывают на разные причины. Уточните у оператора.","⚠ Сәйкессіздік: жабдық хабары мен оператор пікірі әр түрлі себепті көрсетеді. Оператордан нақтылаңыз."],
unk:["Причина не распознана — требуется уточнение у оператора.","Себеп анықталмады — оператордан нақтылау қажет."],
confd:["Подтверждено мастером","Шебер растады"],pend:["Ожидает подтверждения","Растауды күтуде"],
csv:["Экспорт CSV","CSV экспорты"],prt:["Печать","Басып шығару"],pdf:["Сохранить в PDF","PDF сақтау"],rst:["Сбросить демо-данные","Демо деректерді қалпына келтіру"],
sum:["Итоги смены","Ауысым қорытындысы"],loss:["Потери времени по причинам","Себептер бойынша уақыт шығыны"],
saved:["Сохранено","Сақталды"],added:["Остановка добавлена","Тоқтау қосылды"],reset:["Данные сброшены","Деректер қалпына келтірілді"],
exp:["CSV-файл скачан","CSV файлы жүктелді"],bad:["Проверьте время: конец должен быть позже начала, смена 08:00–16:00","Уақытты тексеріңіз: соңы басынан кейін болуы керек, ауысым 08:00–16:00"],
need:["Заполните сообщение оборудования","Жабдық хабарын толтырыңыз"],lang:["ҚАЗ","РУС"],
note:["Прототип: данные хранятся в браузере (localStorage), анализ — демонстрационный.","Прототип: деректер браузерде (localStorage) сақталады, талдау — демо."],
share:["Доля","Үлесі"],none:["Нет данных","Деректер жоқ"],cnt:["Остановок","Тоқтаулар саны"]};
Object.assign(T,{who:["Мастер (ФИО)","Шебер (аты-жөні)"],needwho:["Укажите имя мастера","Шебердің атын көрсетіңіз"],hist:["Журнал решений","Шешімдер журналы"],undo:["Откатить решение","Шешімді қайтару"],pareto:["Диаграмма Парето: потери по причинам","Парето: себептер бойынша шығын"],search:["Поиск…","Іздеу…"],delb:["Удалить","Жою"],pending:["Не подтверждено","Расталмаған"],stall:["Любой статус","Кез келген мәртебе"],cum:["накопл.","жинақ."],sortT:["По времени","Уақыт бойынша"],sortD:["По длительности","Ұзақтығы бойынша"],deld:["Остановка удалена","Тоқтау жойылды"],undone:["Решение отменено","Шешім қайтарылды"],noh:["Решений пока нет","Шешім жоқ"],when:["Когда","Қашан"],by:["Кто","Кім"],chgd:["Изменение","Өзгеріс"],unp:["Необработано","Өңделмеген"]});
const C={equipment:["Поломка","Ақау"],changeover:["Переналадка","Қайта баптау"],material:["Ожидание сырья","Шикізат күту"],other:["Иное","Басқа"]};
const RULES={equipment:/давлен|утечк|течь|течи|неисправ|поломк|авари|перегрев|датчик|ошибк|насос|контур|ақау|қысым/i,material:/бункер|гранул|сырь|материал|шикізат|дозатор/i,changeover:/переналад|смена пресс|смена форм|оснастк|форм[аыу] |баптау/i};
const cc=k=>k=="equipment"?"var(--er)":k=="material"?"var(--wr)":k=="changeover"?"var(--ok)":"var(--ac)";
const WHY={equipment:["Сообщение о падении давления и устранённая утечка указывают на технический сбой оборудования.","Қысымның түсуі және жойылған ағып кету жабдықтағы техникалық ақауды көрсетеді."],material:["Низкий уровень в бункере и поступление гранул указывают на ожидание сырья.","Бункердегі деңгейдің төмендігі және түйіршіктердің келуі шикізат күтуін көрсетеді."],changeover:["Признаки смены оснастки или формы указывают на переналадку.","Оснастка/қалып ауыстыру белгілері қайта баптауды көрсетеді."],org:["В тексте есть признаки организационной причины (персонал, решение мастера).","Мәтінде ұйымдастырушылық себеп белгілері бар (персонал, шебер шешімі)."],quality:["Упоминание брака или дефектов указывает на проблему качества.","Ақау не дефект аталуы сапа мәселесін көрсетеді."],other:["Ключевые признаки не найдены.","Негізгі белгілер табылмады."]};
const REC={equipment:["Проверить уплотнения и контур давления, добавить плановый осмотр и датчик давления в ТО.","Тығыздағыштар мен қысым контурын тексеру, жоспарлы қарау мен қысым датчигін ТҚ-ға қосу."],material:["Настроить сигнал минимального уровня и заказ сырья заранее; согласовать график подачи гранул.","Ең төмен деңгей сигналын және шикізатты алдын ала тапсыруды баптау; беру кестесін келісу."],changeover:["Стандартизировать переналадку (SMED), подготовить оснастку заранее.","Қайта баптауды стандарттау (SMED), оснастканы алдын ала дайындау."],org:["Уточнить регламент действий персонала, назначить ответственного.","Персонал регламентін нақтылау, жауапты тағайындау."],quality:["Проверить параметры процесса и сырьё, ввести контроль первых изделий.","Процесс параметрлерін және шикізатты тексеру, алғашқы өнімдерді бақылау."],other:["Попросить оператора уточнить причину и описать её подробнее.","Оператордан себепті нақтылап жазуын сұрау."]};
const SEED=[{id:1,s:"09:40",e:"10:10",msg:"Падение давления в контуре",com:"Утечку устранили, оборудование запустили после проверки",cat:"equipment",ok:false,mc:""},{id:2,s:"14:00",e:"14:20",msg:"Низкий уровень в бункере",com:"Гранулы поступили ближе к концу остановки",cat:"material",ok:false,mc:""}];
let J=[];const ENG0={brk:30,cyc:30,cav:2,total:1440,bad:72},EK="shiftai_eng";let ENG=(()=>{try{return Object.assign({},ENG0,JSON.parse(localStorage.getItem(EK)))}catch(e){return{...ENG0}}})();
let L=0,page="dash",flt="all",stf="all",srt="t",q="",sel=0,ST=load();
function load(){try{const x=JSON.parse(localStorage.getItem(KEY));if(x&&x.stops){L=x.L||0;J=x.J||[];return x.stops.map(y=>({...y,cat:C[y.cat]?y.cat:"other"}))}}catch(e){}return JSON.parse(JSON.stringify(SEED))}
function save(){try{localStorage.setItem(EK,JSON.stringify(ENG));localStorage.setItem(KEY,JSON.stringify({L,J,stops:ST}))}catch(e){}}
const t=k=>T[k][L],cn=k=>C[k][L],$=id=>document.getElementById(id);
const mm=s=>{const[a,b]=s.split(":").map(Number);return a*60+b},dur=x=>mm(x.e)-mm(x.s);
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const col=v=>v>=85?"var(--ok)":v>=70?"var(--wr)":"var(--er)";
function stats(){const d=ST.reduce((a,x)=>a+dur(x),0),pl=SHIFT-ENG.brk,run=pl-d,good=ENG.total-ENG.bad,idl=ENG.cyc/ENG.cav;
const A=pl>0?Math.max(0,run)/pl*100:0,P=run>0?idl*ENG.total/60/run*100:0,Q=ENG.total>0?good/ENG.total*100:0,o=A*P*Q/10000;
return{d,pl,run,idl,A,P,Q,good,lack:Math.max(0,PLAN-good),oee:o,pct:good/PLAN*100}}
const f1=n=>n.toFixed(1).replace(".",","),f0=n=>Math.round(n);
function detect(s){for(const k in RULES)if(RULES[k].test(s))return k;return null}
function analyze(x){const a=detect(x.msg),b=detect(x.com),conflict=!!(a&&b&&a!==b),c=a||b||"other";return{c,conflict,a,b,long:dur(x)>=30}}
function toast(k,err){const e=document.createElement("div");e.className="t"+(err?" e":"");e.textContent=t(k);$("toast").appendChild(e);setTimeout(()=>e.remove(),2800)}
function ring(v,c,l){const r=52,p=2*Math.PI*r;return `<svg width="130" height="130" viewBox="0 0 130 130"><circle cx="65" cy="65" r="${r}" fill="none" stroke="#0b1428" stroke-width="13"/><circle cx="65" cy="65" r="${r}" fill="none" stroke="${c}" stroke-width="13" stroke-linecap="round" stroke-dasharray="${p*Math.min(v,100)/100} ${p}" transform="rotate(-90 65 65)" style="transition:1s"/><text x="65" y="63" text-anchor="middle" fill="#e6edf8" font-size="22" font-weight="700">${f1(v)}%</text><text x="65" y="82" text-anchor="middle" fill="#8fa0bf" font-size="11">${l}</text></svg>`}
function bar(l,v,c){return `<div class="k">${l} — <b style="color:${c}">${f1(v)}%</b></div><div class="bar"><i style="width:${Math.min(v,100)}%;background:${c}"></i></div>`}
function timeline(){return `<div class="tl">${ST.map(x=>`<i title="${esc(x.msg)}" style="left:${(mm(x.s)-480)/SHIFT*100}%;width:${dur(x)/SHIFT*100}%;background:${x.cat=="equipment"?"var(--er)":x.cat=="material"?"var(--wr)":"var(--ac)"}"></i>`).join("")}</div><div class="k" style="display:flex;justify-content:space-between"><span>08:00</span><span>12:00</span><span>16:00</span></div>`}
function lossBy(){const m={};ST.forEach(x=>m[x.cat]=(m[x.cat]||0)+dur(x));return m}
function lossBars(){const m=lossBy(),d=stats().d;return Object.keys(m).length?Object.keys(m).map(k=>bar(`${cn(k)}: ${m[k]} ${t("min")}`,m[k]/d*100,k=="equipment"?"var(--er)":k=="material"?"var(--wr)":"var(--ac)")).join(""):`<div class="k">${t("none")}</div>`}
function dash(){const s=stats();return `<h2>${t("dash")}</h2><p class="sub">${t("sub")}</p><div class="grid">
<div class="card"><div class="k">${t("plan")}</div><div class="v">${PLAN} <small class="k">${t("pcs")}</small></div></div>
<div class="card"><div class="k">${t("fact")}</div><div class="v ok">${s.good} <small class="k">${t("pcs")}</small></div></div>
<div class="card"><div class="k">${t("lack")}</div><div class="v er">${s.lack} <small class="k">${t("pcs")}</small></div></div>
<div class="card"><div class="k">${t("dt")}</div><div class="v wr">${s.d} <small class="k">${t("min")}</small></div></div><div class="card"><div class="k">${t("unp")}</div><div class="v ${ST.some(x=>!x.ok)?"wr":"ok"}">${ST.filter(x=>!x.ok).length}</div></div></div>
<div class="grid g2"><div class="card"><div class="k">${t("comp")}</div><div style="display:flex;gap:6px;flex-wrap:wrap;justify-content:space-around;margin-top:10px">${ring(s.oee,col(s.oee),"OEE")}${ring(s.A,col(s.A),t("av"))}${ring(s.P,col(s.P),t("pf"))}${ring(s.Q,col(s.Q),t("ql"))}</div></div>
<div class="card"><div class="k">${t("cmp")}</div>${bar(`${s.good} / ${PLAN}`,s.pct,col(s.pct))}<div class="k" style="margin-top:14px">${t("loss")}</div>${lossBars()}</div></div>
<div class="card" style="margin-top:14px"><div class="k">${t("tl")}</div>${timeline()}</div>`}
function rowsHtml(list){return list.map(x=>`<tr><td>${x.s}–${x.e}</td><td>${dur(x)} ${t("min")}</td><td>${esc(x.msg)}</td><td>${esc(x.com)||"—"}</td><td>${x.ok?"✔ ":""}<span class="tag ${x.cat}">${cn(x.cat)}</span></td><td class="noprint"><button class="btn" onclick="detail(${x.id})">${t("det")}</button></td></tr>`).join("")}
function setEng(k,v){v=parseFloat(String(v).replace(",","."));if(!isFinite(v)||v<0)return toast("bad",1);ENG[k]=v;save();toast("saved");render()}
function oeePage(){const s=stats(),q=(a,b)=>L?b:a,w=[];
if(s.run<=0)w.push(q("Время работы ≤ 0: остановки не могут превышать плановое время.","Жұмыс уақыты ≤ 0: тоқтаулар жоспарлы уақыттан аспауы керек."));
if(ENG.bad>ENG.total)w.push(q("Брак больше общего количества изделий.","Ақау өнімнің жалпы санынан көп."));
if(ENG.cav<1||ENG.cyc<=0)w.push(q("Укажите гнёзда ≥ 1 и цикл > 0.","Ұя ≥ 1 және цикл > 0 көрсетіңіз."));
if(s.P>100)w.push(q("Производительность выше 100%: проверьте идеальный цикл, число гнёзд и счётчик изделий.","Өнімділік 100%-дан жоғары: циклді, ұяларды және санауышты тексеріңіз."));
const inp=(k,l)=>`<div><div class="k">${l}</div><input type="number" min="0" step="any" value="${ENG[k]}" onchange="setEng('${k}',this.value)"></div>`;
return `<h2>OEE Analytics</h2><p class="sub">${q("Расчёт из исходных данных смены S01. Изменение любого поля пересчитывает всё приложение.","S01 ауысымының бастапқы деректерінен есептеу. Кез келген өріс өзгерсе, бүкіл қолданба қайта есептеледі.")}</p>
${w.map(x=>`<div class="box w">⚠ ${x}</div>`).join("")}
<div class="card"><div class="k">${q("Исходные данные (демо: контрольный пример S01)","Бастапқы деректер (демо: S01 бақылау мысалы)")}</div><div class="row" style="margin-top:8px">${inp("brk",q("Плановый обед, мин","Жоспарлы түскі ас, мин"))}${inp("cyc",q("Идеальный цикл, с","Идеал цикл, с"))}${inp("cav",q("Гнёзда формы","Қалып ұялары"))}${inp("total",q("Всего изделий","Барлық өнім"))}${inp("bad",q("Брак","Ақау"))}</div>
<div class="k">${q("Остановки берутся из журнала","Тоқтаулар журналдан алынады")}: ${ST.length} · ${s.d} ${t("min")}</div></div>
<div class="grid g2"><div class="card"><div class="k">${q("Расчёт по шагам","Қадамдық есептеу")}</div><div style="line-height:1.9;margin-top:8px">
${q("Плановое время","Жоспарлы уақыт")} = ${SHIFT} − ${ENG.brk} = <b>${s.pl}</b> ${t("min")}<br>
${q("Время работы","Жұмыс уақыты")} = ${s.pl} − ${s.d} = <b>${s.run}</b> ${t("min")}<br>
<b class="ac">A</b> = ${s.run} / ${s.pl} = <b>${f1(s.A)}%</b><br>
${q("Время на 1 изделие","1 өнімге уақыт")} = ${ENG.cyc} / ${ENG.cav} = <b>${f1(s.idl)}</b> ${q("с","с")}<br>
<b class="ac">P</b> = (${f1(s.idl)} × ${ENG.total} / 60) / ${s.run} = <b>${f1(s.P)}%</b><br>
${q("Годных","Жарамды")} = ${ENG.total} − ${ENG.bad} = <b>${s.good}</b><br>
<b class="ac">Q</b> = ${s.good} / ${ENG.total} = <b>${f1(s.Q)}%</b><br>
<b class="ac">OEE</b> = A × P × Q = <b style="font-size:20px;color:${col(s.oee)}">${f1(s.oee)}%</b></div></div>
<div class="card"><div class="k">${q("Простыми словами","Қарапайым тілмен")}</div><div style="line-height:1.7;margin-top:8px">${q(
`Из ${s.pl} плановых минут станок работал ${s.run}. За это время он выдал ${ENG.total} изделий, из них ${s.good} годных. Самая слабая часть сейчас — ${s.A<=s.P&&s.A<=s.Q?"доступность (простои)":s.P<=s.Q?"производительность (скорость)":"качество (брак)"}.`,
`${s.pl} жоспарлы минуттың ${s.run} минутында станок жұмыс істеді. Осы уақытта ${ENG.total} өнім шықты, оның ${s.good} жарамды. Қазіргі ең әлсіз көрсеткіш — ${s.A<=s.P&&s.A<=s.Q?"қолжетімділік (тоқтаулар)":s.P<=s.Q?"өнімділік (жылдамдық)":"сапа (ақау)"}.`)}</div>
<div class="grid" style="margin-top:12px">${ring(s.oee,col(s.oee),"OEE")}</div>
<button class="btn" style="margin-top:12px" onclick="Object.assign(ENG,ENG0);save();toast('reset');render()">${q("Вернуть значения S01","S01 мәндерін қайтару")}</button></div></div>`}
const ts=()=>new Date().toLocaleString(L?"kk-KZ":"ru-RU");
function histHtml(id){const h=J.filter(e=>id==null||e.id==id).slice().reverse();return h.length?`<div class="tw"><table><tr><th>${t("when")}</th><th>${t("by")}</th><th>ID</th><th>${t("chgd")}</th><th>${t("mc")}</th></tr>${h.map(e=>`<tr><td>${esc(e.ts)}</td><td>${esc(e.who)}</td><td>${e.id}</td><td>${esc(cn(e.from))} → ${esc(cn(e.to))}</td><td>${esc(e.mc||"")}</td></tr>`).join("")}</table></div>`:`<div class="k">${t("noh")}</div>`}
function pareto(){const m=lossBy(),d=stats().d;let c=0;const e=Object.entries(m).sort((a,b)=>b[1]-a[1]);return e.length&&d?e.map(([k,v])=>{c+=v;return `<div class="k">${cn(k)}: ${v} ${t("min")} (${f0(v/d*100)}%) · ${t("cum")} ${f0(c/d*100)}%</div><div class="bar"><i style="width:${v/e[0][1]*100}%;background:${cc(k)}"></i></div>`}).join(""):`<div class="k">${t("none")}</div>`}
function downPage(){const qq=q.toLowerCase(),list=ST.filter(x=>(flt=="all"||x.cat==flt)&&(stf=="all"||(stf=="ok")==x.ok)&&(!qq||(x.msg+" "+x.com).toLowerCase().includes(qq))).sort((a,b)=>srt=="d"?dur(b)-dur(a):mm(a.s)-mm(b.s));
return `<h2>${t("down")}</h2><p class="sub">${t("sub")}</p><div class="card"><div class="row"><input value="${esc(q)}" placeholder="${t("search")}" onchange="q=this.value;render()"><select onchange="flt=this.value;render()"><option value="all">${t("all")}</option>${Object.keys(C).map(k=>`<option value="${k}" ${flt==k?"selected":""}>${cn(k)}</option>`).join("")}</select><select onchange="stf=this.value;render()"><option value="all">${t("stall")}</option><option value="ok" ${stf=="ok"?"selected":""}>${t("confd")}</option><option value="no" ${stf=="no"?"selected":""}>${t("pending")}</option></select><select onchange="srt=this.value;render()"><option value="t">${t("sortT")}</option><option value="d" ${srt=="d"?"selected":""}>${t("sortD")}</option></select></div>
<div class="tw"><table><tr><th>${t("st")}–${t("en")}</th><th>${t("du")}</th><th>${t("ms")}</th><th>${t("co")}</th><th>${t("ct")}</th><th></th></tr>${rowsHtml(list)||`<tr><td colspan="6">${t("none")}</td></tr>`}</table></div></div>
<div class="card" style="margin-top:14px"><div class="k">${t("pareto")}</div>${pareto()}</div>
<div class="card" style="margin-top:14px"><h3 style="margin-top:0">${t("add")}</h3><div class="row"><div><div class="k">${t("st")}</div><input id="ns" type="time" value="11:00" min="08:00" max="16:00"></div><div><div class="k">${t("en")}</div><input id="ne" type="time" value="11:15" min="08:00" max="16:00"></div></div>
<div class="row"><div><div class="k">${t("ms")}</div><input id="nm"></div><div><div class="k">${t("co")}</div><input id="nc"></div><button class="btn pr" onclick="addStop()">${t("addb")}</button></div></div>`}
function addStop(){const s=$("ns").value,e=$("ne").value,m=$("nm").value.trim(),c=$("nc").value.trim();
if(!s||!e||mm(e)<=mm(s)||mm(s)<480||mm(e)>960)return toast("bad",1);if(!m)return toast("need",1);
const id=Math.max(0,...ST.map(x=>x.id))+1,x={id,s,e,msg:m,com:c,cat:"other",ok:false,mc:""};x.cat=analyze(x).c;ST.push(x);ST.sort((a,b)=>mm(a.s)-mm(b.s));save();toast("added");render()}
function detail(id){const x=ST.find(y=>y.id==id);$("mb").innerHTML=`<h3 style="margin-top:0">${x.s}–${x.e} · ${dur(x)} ${t("min")}</h3><div class="k">${t("ms")}</div><textarea id="em">${esc(x.msg)}</textarea><div class="k" style="margin-top:8px">${t("co")}</div><textarea id="ec">${esc(x.com)}</textarea><div class="k" style="margin-top:8px">${t("ct")}: ${x.ok?"✔ ":""}<span class="tag ${x.cat}">${cn(x.cat)}</span></div><div class="row" style="margin-top:14px"><button class="btn pr" onclick="saveCom(${id})">${t("save")}</button><button class="btn" onclick="sel=${id};$('modal').classList.remove('on');go('ai')">${t("ai")}</button><button class="btn dg" onclick="delStop(${id})">${t("delb")}</button><button class="btn" onclick="$('modal').classList.remove('on')">${t("close")}</button></div>`;$("modal").classList.add("on")}
function saveCom(id){const x=ST.find(y=>y.id==id),m=$("em").value.trim();if(!m)return toast("need",1);x.msg=m;x.com=$("ec").value.trim();if(!x.ok)x.cat=analyze(x).c;save();$("modal").classList.remove("on");toast("saved");render()}
function delStop(id){if(!confirm(t("delb")+"?"))return;ST=ST.filter(y=>y.id!=id);J=J.filter(e=>e.id!=id);if(sel==id)sel=0;save();$("modal").classList.remove("on");toast("deld");render()}
function aiPage(){const x=ST.find(y=>y.id==sel);let h=`<h2>${t("ai")}</h2><p class="sub">${t("demo")}</p><div class="card"><div class="row"><select id="as" onchange="sel=+this.value;render()"><option value="0">${t("sel")}</option>${ST.map(y=>`<option value="${y.id}" ${y.id==sel?"selected":""}>${y.s}–${y.e} · ${esc(y.msg)}</option>`).join("")}</select></div>`;
if(x){const a=analyze(x),c=a.c;h+=`<div class="box"><b>${t("ms")}:</b> ${esc(x.msg)}<br><b>${t("co")}:</b> ${esc(x.com)||"—"}<br><b>${t("du")}:</b> ${dur(x)} ${t("min")}</div>`;
if(a.conflict)h+=`<div class="box w">${t("mis")}<br>${t("ms")} → ${cn(a.a)}; ${t("co")} → ${cn(a.b)}</div>`;
else if(!a.a&&!a.b)h+=`<div class="box w">${t("unk")}</div>`;
h+=`<div class="box"><b>${t("cause")}:</b> ${cn(c)}<br><b>${t("ct")}:</b> <span class="tag ${c}">${cn(c)}</span><br><b>${t("why")}:</b> ${WHY[c][L]}${a.long?` (${t("du")}: ${dur(x)} ${t("min")})`:""}<br><b>${t("rec")}:</b> ${REC[c][L]}</div>
<div class="box"><b>${x.ok?"✔ "+t("confd"):t("pend")}</b> · ${t("ct")}: <span class="tag ${x.cat}">${cn(x.cat)}</span></div>
<div class="row"><div><div class="k">${t("chg")}</div><select id="cs">${Object.keys(C).map(k=>`<option value="${k}" ${k==c?"selected":""}>${cn(k)}</option>`).join("")}</select></div></div>
<div class="row"><div><div class="k">${t("who")}</div><input id="wh" value="${esc(ENG.who||"")}"></div></div><div class="k">${t("mc")}</div><textarea id="mc">${esc(x.mc)}</textarea><div class="row" style="margin-top:12px"><button class="btn pr" onclick="decide()">${t("conf")} / ${t("save")}</button>${J.some(e=>e.id==x.id&&!e.u)?`<button class="btn" onclick="undo(${x.id})">${t("undo")}</button>`:""}</div><div class="k">${t("hist")}</div>${histHtml(x.id)}`}
return h+"</div>"}
function decide(){const x=ST.find(y=>y.id==sel),who=$("wh").value.trim();if(!who)return toast("needwho",1);const from=x.cat;ENG.who=who;x.cat=$("cs").value;x.mc=$("mc").value.trim();x.ok=true;J.push({ts:ts(),who,id:x.id,from,to:x.cat,mc:x.mc});save();toast("saved");render()}
function undo(id){const x=ST.find(y=>y.id==id),l=J.slice().reverse().find(e=>e.id==id&&!e.u);if(!l)return;l.u=1;x.cat=l.from;x.ok=false;J.push({ts:ts(),who:ENG.who||"—",id,from:l.to,to:l.from,mc:"↩",u:1});save();toast("undone");render()}
function repPage(){const s=stats(),m=lossBy();
return `<h2>${t("rep")}</h2><p class="sub">${t("sub")}</p><div class="row noprint" style="justify-content:flex-start"><button class="btn pr" onclick="csv()">${t("csv")}</button><button class="btn" onclick="window.print()">${t("prt")}</button><button class="btn" onclick="window.print()">${t("pdf")}</button></div>
<div class="grid"><div class="card"><div class="k">${t("sum")}</div><div style="line-height:1.8;margin-top:6px">${t("plan")}: <b>${PLAN}</b><br>${t("fact")}: <b class="ok">${s.good}</b><br>${t("lack")}: <b class="er">${s.lack}</b><br>${t("cmp")}: <b>${f1(s.pct)}%</b></div></div>
<div class="card"><div class="k">${t("oee")}</div><div style="line-height:1.8;margin-top:6px">${t("av")}: <b>${f1(s.A)}%</b><br>${t("pf")}: <b>${f1(s.P)}%</b><br>${t("ql")}: <b>${f1(s.Q)}%</b><br>OEE: <b class="ac">${f1(s.oee)}%</b></div></div>
<div class="card"><div class="k">${t("dt")}</div><div class="v wr">${s.d} ${t("min")}</div><div class="k">${ST.length} ${t("cnt").toLowerCase()}</div></div></div>
<div class="card" style="margin-top:14px"><div class="k">${t("loss")}</div><div class="tw"><table><tr><th>${t("ct")}</th><th>${t("min")}</th><th>${t("share")}</th></tr>${Object.keys(m).map(k=>`<tr><td>${cn(k)}</td><td>${m[k]}</td><td>${f0(m[k]/s.d*100)}%</td></tr>`).join("")||`<tr><td colspan="3">${t("none")}</td></tr>`}</table></div><div style="margin-top:12px">${lossBars()}</div></div>
<div class="card" style="margin-top:14px"><div class="tw"><table><tr><th>${t("st")}–${t("en")}</th><th>${t("du")}</th><th>${t("ms")}</th><th>${t("co")}</th><th>${t("ct")}</th><th class="noprint"></th></tr>${rowsHtml(ST).replace(/<td class="noprint">.*?<\/td>/g,'<td class="noprint"></td>')}</table></div></div><div class="card" style="margin-top:14px"><div class="k">${t("hist")}</div>${histHtml()}</div>`}
function csv(){const q=v=>'"'+String(v).replace(/"/g,'""')+'"',s=stats();
const r=[["Raduga KDR","TPA-01","S01"],[],[t("plan"),PLAN],[t("fact"),s.good],[t("lack"),s.lack],["OEE %",f1(s.oee)],[t("av")+" %",f1(s.A)],[t("pf")+" %",f1(s.P)],[t("ql")+" %",f1(s.Q)],[t("dt"),s.d],[],[t("st"),t("en"),t("du"),t("ms"),t("co"),t("ct"),t("mc")]];
ST.forEach(x=>r.push([x.s,x.e,dur(x),x.msg,x.com,cn(x.cat),x.mc]));r.push([],[t("hist")],[t("when"),t("by"),"ID",t("chgd")]);J.forEach(e=>r.push([e.ts,e.who,e.id,cn(e.from)+" -> "+cn(e.to),e.mc||""]));
const b=new Blob(["\ufeff"+r.map(a=>a.map(q).join(";")).join("\r\n")],{type:"text/csv;charset=utf-8"}),u=URL.createObjectURL(b),a=document.createElement("a");a.href=u;a.download="SHIFT-AI-report-S01.csv";document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(u),1000);toast("exp")}
function render(){const P={dash,oee:oeePage,down:downPage,ai:aiPage,rep:repPage};
$("nav").innerHTML=["dash","oee","down","ai","rep"].map(k=>`<button class="${page==k?"on":""}" onclick="go('${k}')">${t(k)}</button>`).join("");
$("lg").textContent=t("lang");document.documentElement.lang=L?"kk":"ru";
$("m").innerHTML=P[page]()+`<div class="note noprint">${t("note")} <button class="btn dg" onclick="resetAll()">${t("rst")}</button></div>`}
function go(p){page=p;render();scrollTo(0,0)}
function resetAll(){ST=JSON.parse(JSON.stringify(SEED));J=[];q="";stf="all";flt="all";sel=0;save();toast("reset");render()}
$("lg").onclick=()=>{L=1-L;save();render()};
$("modal").onclick=e=>{if(e.target.id=="modal")$("modal").classList.remove("on")};
render();
</script></body></html>

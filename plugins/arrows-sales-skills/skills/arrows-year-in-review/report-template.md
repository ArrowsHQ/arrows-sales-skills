# Report template

This is the report page for the arrows-year-in-review skill, as one HTML page in the code block below. Copy the whole page in that code block exactly, and fill in only the data, as the skill's steps describe.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Year in review</title>
<style>
:root{
  color-scheme:light;
  --paper:#F7F6F3; --card:#FFFFFF; --ink:#171614; --ink-70:rgba(23,22,20,.7); --ink-50:rgba(23,22,20,.58); --ink-30:rgba(23,22,20,.3);
  --line:#E9E8E4; --chip:#F3F2EF; --track:#ECEAE6;
  --green:#1F8A4C; --green-soft:#E8F4EC;
  --red:#D33A24; --red-soft:#FCEAE6;
  --gold:#FEBC22; --gold-soft:#FFF4D6; --gold-text:#8A5A00;
  --display:'Plus Jakarta Sans',system-ui,-apple-system,'Segoe UI',sans-serif;
}
*{box-sizing:border-box}
body{margin:0;background:var(--paper);color:var(--ink);font:14px/1.5 "Plus Jakarta Sans",system-ui,-apple-system,"Segoe UI","Helvetica Neue",Arial,sans-serif;-webkit-font-smoothing:antialiased}
.wrap{max-width:960px;margin:0 auto;padding:16px 16px 40px}
.num{font-variant-numeric:tabular-nums}
.chip{display:block;font-family:var(--display);font-size:18px;font-weight:700;letter-spacing:-.2px;color:var(--ink)}
.hero{background:#171614;color:#FFFFFF;position:relative;border-radius:4px;padding:20px 24px 18px}
.hero h1{font-family:var(--display);font-feature-settings:"lnum","tnum";color:#FFFFFF;font-size:32px;line-height:1.12;letter-spacing:-.6px;font-weight:700;margin:0 0 4px;max-width:760px}
.hero .sub{color:rgba(255,255,255,.75);font-size:15px;margin:0 0 16px}
.health{display:flex;height:10px;border-radius:2px;overflow:hidden;background:rgba(250,248,245,.15)}
.g-fill{background:var(--green)}
.r-fill{background:var(--red)}
.stats{display:grid;grid-template-columns:repeat(4,1fr);margin-top:14px;border-top:1px solid rgba(250,248,245,.16)}
.stat{padding:14px 12px 0 0}
.stat+.stat{padding-left:16px;border-left:1px solid rgba(250,248,245,.16)}
.stat .n{font-family:var(--display);font-feature-settings:"lnum","tnum";font-size:28px;font-weight:700;letter-spacing:-.5px}
.stat .l{font-size:12px;color:rgba(255,255,255,.75)}
.stat .key{display:inline-block;width:8px;height:8px;border-radius:2px;margin-right:6px;vertical-align:1px}
.card{background:var(--card);border:1px solid var(--line);border-radius:4px;padding:20px 22px;margin-top:16px}
.head{display:flex;justify-content:space-between;align-items:baseline;margin-bottom:6px;padding-bottom:10px;border-bottom:1px solid var(--line)}
.hint{font-size:12px;color:var(--ink-50)}
.item{border-top:1px solid var(--line)}
.head + .item{border-top:0}
.row{display:grid;grid-template-columns:26px 1fr 14px;gap:6px;padding:10px 0;align-items:start}
details.item summary{list-style:none;cursor:pointer}
details.item summary::-webkit-details-marker{display:none}
details.item summary .row::after{content:"";width:7px;height:7px;border-right:1.5px solid var(--ink-30);border-bottom:1.5px solid var(--ink-30);transform:rotate(-45deg);margin-top:7px;transition:transform .15s}
details.item[open] summary .row::after{transform:rotate(45deg)}
details.item summary:hover .row::after{border-color:var(--ink-70)}
.mark.dot::before{content:"";display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--ink-30);margin-top:6px}
.mark.dot.r::before{background:var(--red)}
.mark.dot.g::before{background:var(--green)}
.tick{width:16px;height:16px;border-radius:50%;background:var(--green);color:#fff;font-size:10px;font-weight:700;display:flex;align-items:center;justify-content:center;margin-top:2px}
.title{font-weight:600}
.who{font-size:12px;color:var(--ink-50);font-weight:400;margin-left:6px}
.sub2{font-size:13px;color:var(--ink-70)}
.detail{margin:0 20px 12px 28px;padding:10px 12px;background:#F5F4F1;border-radius:6px;font-size:13px;color:var(--ink-70)}
.detail ul,.detail ol{margin:0;padding-left:18px}
.detail ol li{color:var(--ink)}
.detail .ctx{margin-top:8px;font-size:12px;color:var(--ink-50)}
a.stat{display:block;color:inherit;text-decoration:none;cursor:pointer}
a.stat:hover .l{text-decoration:underline;text-underline-offset:2px}
section[id]{scroll-margin-top:12px}
.cols{display:grid;grid-template-columns:1fr 1fr}
.cols > .item:nth-child(odd){padding-right:22px;border-right:1px solid var(--line)}
.cols > .item:nth-child(even){padding-left:22px}
.num-badge{width:22px;height:22px;border-radius:50%;background:var(--ink);color:#fff;font-size:12px;font-weight:700;display:flex;align-items:center;justify-content:center;margin-top:-1px}
.cols > .item:nth-child(-n+2){border-top:0}
.detail li+li{margin-top:3px}
.next{color:var(--ink);font-size:13px}
.next::before{content:"→ ";color:var(--ink-30)}
.qline{margin:3px 0 2px}
.tag.r{background:var(--red-soft);color:var(--red)}
.tag.g{background:var(--green-soft);color:var(--green)}
.tag.n{background:var(--chip);color:var(--ink-70)}
.empty{font-size:13px;color:var(--ink-50);padding:6px 0}
.rep-row{display:grid;grid-template-columns:190px 1fr;gap:12px}
.minibar{display:flex;height:8px;border-radius:2px;overflow:hidden;background:var(--track);margin-top:6px;max-width:220px}
.more{font-size:12px;color:var(--ink-50);padding-top:10px;border-top:1px solid var(--line)}
.r-al{text-align:right}
.meta{font-size:12px;color:var(--ink-50)}
footer{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;margin-top:20px;font-size:12px;color:var(--ink-50)}
footer details summary{cursor:pointer}
footer a{color:var(--ink-70);text-decoration:underline;text-underline-offset:2px}
footer a:hover{color:var(--ink)}
.about{max-width:680px;margin-top:6px;padding:12px 14px;background:var(--card);border:1px solid var(--line);border-radius:4px;color:var(--ink-70);font-size:13px}
.about p{margin:0 0 8px}
.about p:last-child{margin:0}
.about b{color:var(--ink);font-weight:600}
.tag.g{color:#127A3E!important}
.y-fill{background:var(--gold)}
.mark.dot.y::before{background:var(--gold)}
.tag.y{background:var(--gold-soft);color:var(--gold-text)}
.hero{padding:30px 28px 22px}
.eyebrow{font-size:12px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;opacity:.75;margin:0 0 8px}
.hero h1{font-size:clamp(40px,8vw,64px);line-height:1;letter-spacing:-1.5px;font-weight:800;margin:0 0 12px}
.lede{font-size:18px;line-height:1.45;max-width:600px;margin:0 0 18px;color:rgba(255,255,255,.88)}
.hits{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:16px}
.hit{background:var(--card);border:1px solid var(--line);border-top:4px solid var(--ink);border-radius:4px;padding:16px 18px}
.hit.g{border-top-color:var(--green)}.hit.r{border-top-color:var(--red)}.hit.y{border-top-color:var(--gold)}
.hit .k{font-size:12px;font-weight:600;color:var(--ink-50);margin-bottom:6px}
.hit .v{font-family:var(--display);font-size:26px;line-height:1.1;font-weight:800;letter-spacing:-.5px}
.hit .v.q{font-size:19px;line-height:1.3;font-weight:700}
.hit .s{font-size:13px;color:var(--ink-70);margin-top:6px}
.sec{display:flex;align-items:baseline;gap:12px;margin:40px 0 0;padding-bottom:8px;border-bottom:2px solid var(--ink)}
.sec .no{font-family:var(--display);font-size:14px;font-weight:800;color:var(--ink-50)}
.sec h2{font-family:var(--display);font-size:26px;font-weight:800;letter-spacing:-.5px;margin:0}
.sec + .card{margin-top:12px}
.sec + .card .chip{display:none}
.sec + .card .head{justify-content:flex-start}
.tag{display:inline-block;font-size:12px;font-weight:600;border-radius:2px;padding:1px 6px;white-space:nowrap;margin:2px 6px 0 0;background:var(--chip)}
.vs{display:grid;grid-template-columns:62px 1fr 84px;gap:2px 10px;align-items:center;margin-top:6px;max-width:520px;font-size:12px;color:var(--ink-50)}
.vs .bar,.qbar{display:flex;height:8px;border-radius:2px;overflow:hidden;background:var(--track)}
.vs .v{text-align:right;color:var(--ink-70)}
.qrow{display:grid;grid-template-columns:44px 1fr 120px;gap:4px 14px;align-items:center}
.callout{margin-top:12px;padding:12px 14px;background:var(--chip);border-radius:4px;font-size:13px}
.qs{margin:4px 0 0;padding-left:18px;font-size:13px;color:var(--ink-70)}
.qs li+li{margin-top:3px}
@media (max-width:720px){
  .hits{grid-template-columns:1fr 1fr}
  .stats{grid-template-columns:1fr 1fr}
  .card{padding:16px}
  .detail{margin:0 0 12px 28px}
  .head{flex-direction:column;align-items:flex-start;gap:2px}
  .vs{grid-template-columns:54px 1fr 74px}
  .qrow{grid-template-columns:36px 1fr 96px}
}
</style>
</head>
<body>
<div class="wrap" id="app"></div>
<script>
/* Fill in DATA only. Leave everything else as is. */
const DATA = {
  company: "[Company]",
  year: "[year]",
  period: "[Jan 1 – Dec 16, year]",
  pipeline: "[pipeline name]",
  updated: "[date]",
  headline: "[The year in one to three words]",
  summary: "[How it went and how it felt, two short sentences]",
  learnings: [],
  moments: {
    bigWin: { company: "", value: 0, story: "" },
    busiest: { when: "", stat: "", note: "" },
    heard: { quote: "", count: "", note: "" },
    gotAway: { company: "", story: "" }
  },
  numbers: { won: 0, lost: 0, closed: 0, excluded: 0, wonValue: 0, goalValue: 0, goalDeals: 0, lastYearValue: 0, cycle: 0 },
  goalNote: "",
  quarters: [],
  lastQuarter: { expected: 0, closedWon: 0, lost: 0, slipped: 0, expectedValue: 0, wonValue: 0, note: "" },
  worked: [],
  died: [],
  reps: [],
  nextYear: { active: 0, quiet: 0, stale: 0, activeValue: 0, quietValue: 0, staleValue: 0, note: "" },
  changes: [],
  profileCheck: [],
  openQuestions: [],
  howBuilt: "[What was read, what was sampled, what couldn't be measured]"
};

const esc = s => String(s ?? "").replace(/[&<>"]/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" })[c]);
const money = n => !n ? "" : n >= 1e6 ? "$" + (n / 1e6).toFixed(1).replace(/\.0$/, "") + "M" : n >= 1e3 ? "$" + Math.round(n / 1e3) + "k" : "$" + n;
const pct = (a, b) => b > 0 ? Math.max(0, Math.min(100, a / b * 100)) : 0;
const list = a => (a || []).filter(Boolean);
const D = DATA, N = D.numbers || {}, Q = D.lastQuarter || {}, Y = D.nextYear || {}, M = D.moments || {}, team = list(D.reps).length > 0;
const detailBox = d => {
  const lines = Array.isArray(d) ? list(d) : d ? [d] : [];
  return lines.length ? `<div class="detail"><ul>${lines.map(l => `<li>${esc(l)}</li>`).join("")}</ul></div>` : "";
};
const stepsBox = steps => list(steps).length ? `<div class="detail"><ol>${list(steps).map(x => `<li>${esc(x)}</li>`).join("")}</ol></div>` : "";
const item = (mark, title, sub, detail, box0) => {
  const body = `<div class="row">${mark}<div>${title}${sub ? `<div class="sub2">${sub}</div>` : ""}</div></div>`;
  const box = box0 || detailBox(detail);
  return box ? `<details class="item"><summary>${body}</summary>${box}</details>` : `<div class="item">${body}</div>`;
};
const card = (id, title, hint, inner) => inner ? `<section class="card"${id ? ` id="${id}"` : ""}><div class="head"><span class="chip">${title}</span>${hint ? `<span class="hint">${hint}</span>` : ""}</div>${inner}</section>` : "";
const early = x => (x.winsOf && x.winsOf < 5) || (x.lossesOf && x.lossesOf < 5);
const vs = x => `<div class="vs num"><span>Wins</span><div class="bar"><span class="g-fill" style="width:${pct(x.wins, x.winsOf)}%"></span></div><span class="v">${x.wins} of ${x.winsOf}</span><span>Losses</span><div class="bar"><span class="r-fill" style="width:${pct(x.losses, x.lossesOf)}%"></span></div><span class="v">${x.losses} of ${x.lossesOf}</span></div>`;
const earlyTag = `<span class="tag n">Early signal</span>`;
const rate = Math.round(pct(N.won, N.closed));
const goalPct = N.goalValue ? Math.round(N.wonValue / N.goalValue * 100) : N.goalDeals ? Math.round(N.won / N.goalDeals * 100) : 0;
const lastPct = N.lastYearValue ? Math.round(N.wonValue / N.lastYearValue * 100) : 0;
const openN = (Y.active || 0) + (Y.quiet || 0) + (Y.stale || 0);

const hit = (cls, k, v, sub, quote) => v ? `<div class="hit ${cls}"><div class="k">${k}</div><div class="v${quote ? " q" : ""}">${v}</div>${sub ? `<div class="s">${esc(sub)}</div>` : ""}</div>` : "";
const sec = (n, title) => `<div class="sec"><span class="no">${String(n).padStart(2, "0")}</span><h2>${title}</h2></div>`;
const target = goalPct ? `${goalPct}% of the ${N.goalValue ? money(N.goalValue) : N.goalDeals + "-deal"} goal` : lastPct ? `${lastPct}% of last year's ${money(N.lastYearValue)}` : "";

/* Top: the year in a few words, then the quick hits */
let h = `<section class="hero"><p class="eyebrow">${esc(D.company || "Sales team")} · ${esc(D.year || "")} year in review</p><h1>${esc(D.headline)}</h1>${D.summary ? `<p class="lede">${esc(D.summary)}</p>` : ""}<div class="sub">${esc(D.period)}${D.pipeline ? " · " + esc(D.pipeline) : ""}</div>
<div class="stats num"><div class="stat"><div class="n">${N.wonValue ? money(N.wonValue) : N.won}</div><div class="l">${N.wonValue ? `won in ${N.won} deals` : "deals won"}</div></div><div class="stat"><div class="n">${goalPct || lastPct ? (goalPct || lastPct) + "%" : "—"}</div><div class="l">${esc(target) || "no goal or last year to compare"}</div></div><div class="stat"><div class="n">${rate}%</div><div class="l">win rate (${N.won} of ${N.closed})</div></div><div class="stat"><div class="n">${openN}</div><div class="l">open deals going into next year</div></div></div></section>`;
const best = list(D.worked)[0];
const hits = [
  M.bigWin && M.bigWin.company ? hit("g", "Win of the year", esc(M.bigWin.company) + (M.bigWin.value ? " · " + money(M.bigWin.value) : ""), M.bigWin.story) : "",
  M.busiest && M.busiest.when ? hit("y", "Busiest stretch", esc(M.busiest.when), [M.busiest.stat, M.busiest.note].filter(Boolean).join(". ")) : "",
  M.heard && M.heard.quote ? hit("", "The line we heard all year", `“${esc(M.heard.quote)}”`, M.heard.count, true) : "",
  best ? hit("g", "The move that worked", esc(best.move), `On ${best.wins} of ${best.winsOf} wins, ${best.losses} of ${best.lossesOf} losses`, true) : "",
  M.gotAway && M.gotAway.company ? hit("r", "The one that got away", esc(M.gotAway.company), M.gotAway.story) : "",
  openN ? hit("", "Heading into next year", Y.activeValue ? money(Y.activeValue) + " active" : Y.active + " active deals", `${Y.active} active, ${Y.quiet} quiet, ${Y.stale} stale`) : ""
].filter(Boolean);
if (hits.length) h += `<div class="hits">${hits.join("")}</div>`;
let n = 0;

/* The details */
h += sec(++n, "What the year taught us") + card("learnings", "What the year taught us", "Open one for the evidence",
  list(D.learnings).map((l, i) => item(`<span class="num-badge">${i + 1}</span>`, `<span class="title">${esc(l.learning)}</span>`, esc(l.evidence), l.detail)).join(""));
const maxQ = Math.max(1, ...list(D.quarters).map(q => q.wonValue || q.won || 0));
let qs = list(D.quarters).map(q => item(`<span class="mark dot"></span>`, `<div class="qrow"><span class="title">${esc(q.name)}</span><div class="qbar"><span class="g-fill" style="width:${pct(q.wonValue || q.won, maxQ)}%"></span></div><div class="r-al num"><b>${q.wonValue ? money(q.wonValue) : q.won}</b> <span class="meta">${q.won} won · ${q.winRate}%</span></div></div>`, esc([q.note, q.created ? `${q.created} new deals` : ""].filter(Boolean).join(" · ")))).join("");
if (Q.expected) qs += `<div class="callout"><b>Last quarter:</b> ${Q.closedWon} of ${Q.expected} deals dated for it closed won${Q.expectedValue ? ` (${money(Q.wonValue) || "$0"} of ${money(Q.expectedValue)})` : ""}, ${Q.lost} lost, ${Q.slipped} slipped. ${esc(Q.note)}</div>`;
if (D.goalNote) qs += `<div class="callout">${esc(D.goalNote)}</div>`;
h += sec(++n, "Quarter by quarter") + card("quarters", "Quarter by quarter", `${N.won} won of ${N.closed} closed · ${rate}% win rate`, qs);
h += sec(++n, "What worked") + card("worked", "What worked", "Moves on the biggest wins, counted against the losses",
  list(D.worked).map((m, i) => item(`<span class="num-badge">${i + 1}</span>`, `<span class="title">${esc(m.move)}</span>${early(m) ? " " + earlyTag : ""}${vs(m)}`, esc(m.why), m.detail)).join(""));
h += sec(++n, "Where deals died") + card("died", "Where deals died", "The real reasons, from reading the lost and stalled deals",
  list(D.died).map(d => item(`<span class="mark dot r"></span>`, `<span class="title">${esc(d.reason)}</span><div class="qline"><span class="tag r">${d.count} of ${d.of} read</span>${d.stage ? `<span class="tag n">${esc(d.stage)}</span>` : ""}</div>`, esc(d.note), d.detail)).join(""));
if (team) h += sec(++n, "Each rep's year") + card("reps", "Each rep's year", "Each rep's deals, and what stands out in them",
  list(D.reps).map(r => item(`<span class="mark dot"></span>`, `<span class="title">${esc(r.name)}${r.left ? " (left)" : ""}</span>${r.title ? ` <span class="tag">${esc(r.title)}</span>` : ""}<span class="who num">${r.won} won · ${r.lost} lost · ${r.open} open${r.wonValue ? " · " + money(r.wonValue) : ""}</span>`, esc(r.note), r.detail)).join(""));
if (openN) h += sec(++n, "Going into next year") + card("next", "Going into next year", "Open deals by buyer activity in the last 30 days",
  item(`<span class="mark dot g"></span>`, `<span class="title">Active</span><span class="who num">${Y.active} deals${Y.activeValue ? " · " + money(Y.activeValue) : ""}</span>`, "A meeting, buyer reply or booked next step in the last 30 days") +
  item(`<span class="mark dot"></span>`, `<span class="title">Quiet</span><span class="who num">${Y.quiet} deals${Y.quietValue ? " · " + money(Y.quietValue) : ""}</span>`, "Nothing in 30 days, but buyer activity this quarter") +
  item(`<span class="mark dot r"></span>`, `<span class="title">Stale</span><span class="who num">${Y.stale} deals${Y.staleValue ? " · " + money(Y.staleValue) : ""}</span>`, "Nothing since last quarter, or no next step"));
h += sec(++n, "Three changes for next year") + card("changes", "Three changes for next year", "Open one for the first steps",
  list(D.changes).map((c, i) => item(`<span class="num-badge">${i + 1}</span>`, `<span class="title">${esc(c.change)}</span>`, esc(c.why), null, stepsBox(c.steps))).join(""));
h += card("profile", "What the sales profile says, against the year", "Where the written process and the deals disagree", list(D.profileCheck).length ? `<ul class="qs">${list(D.profileCheck).map(q => `<li>${esc(q)}</li>`).join("")}</ul>` : "");
if (list(D.openQuestions).length || list(D.profileCheck).length) h += sec(++n, "For the planning meeting");
h += card("open", "For the planning meeting", "Open questions, with the evidence", list(D.openQuestions).length ? `<ul class="qs">${list(D.openQuestions).map(q => `<li>${esc(q)}</li>`).join("")}</ul>` : "");

h += `<footer><details><summary>How this report works</summary><div class="about">
<p>The top of the page is written last, from everything below it. The page is built from the team's deals this year: every closed and open deal counted, the biggest wins, the furthest-reaching losses and stalled deals read start to finish, plus call recordings and email. Test records, no-shows and stray bookings are left out. It only reads those tools: nothing in the CRM, inboxes or calendars was changed.</p>
<p><b>What worked</b> shows moves seen on far more wins than losses, with both counts. <b>Where deals died</b> comes from reading each deal's calls and emails, not only the CRM's loss reason. <b>Going into next year</b> splits open deals by real buyer activity, not by stage. Each rep's line describes their year; there are no scores or rankings. <b>Early signal</b> means fewer than 5 deals on a side.</p>
<p><b>This time:</b> ${esc(D.howBuilt)}${N.excluded ? ` ${N.excluded} deals left out as not real opportunities.` : ""}</p></div></details><span>Updated ${esc(D.updated)} · Built with Sales Skills by <a href="https://skills.arrows.to" target="_blank" rel="noopener">Arrows</a></span></footer>`;
document.getElementById("app").innerHTML = h;
</script>
</body>
</html>
```
